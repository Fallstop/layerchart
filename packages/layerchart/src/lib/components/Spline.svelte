<script lang="ts" module>
  import type { Snippet } from 'svelte';
  import type { MarkerOptions } from './MarkerWrapper.svelte';
  import type { CommonStyleProps, Without } from '$lib/utils/types.js';
  import type { SVGAttributes } from 'svelte/elements';
  import type { CurveFactory, CurveFactoryLineOnly, Line } from 'd3-shape';

  import {
    createControlledMotion,
    createMotion,
    extractTweenConfig,
    type MotionProp,
    type ResolvedMotion,
  } from '$lib/utils/motion.svelte.js';
  import { accessor, type Accessor } from '../utils/common.js';

  export type SplinePropsWithoutHTML = {
    /**
     * Override data instead of using context
     */
    data?: any;

    /**
     * Pass `<path d={...} />` explicitly instead of calculating
     * from data / context
     */
    pathData?: string | undefined | null;

    /**
     * Override `x` accessor from Chart context
     */
    x?: Accessor;

    /**
     * Override `y` accessor from Chart context
     */
    y?: Accessor;

    /**
     * Whether to animate the drawing of the path over time.
     * Pass either `true` or an object with transition options to
     * enable the transition.
     *
     * Works best with `tweened` disabled.
     */
    draw?: boolean | Parameters<typeof _drawTransition>[1];

    /**
     * Enable streaming mode for smooth horizontal scrolling when data shifts.
     * When enabled, the path will slide horizontally as new points are added
     * and old points are removed, instead of vertically morphing.
     *
     * Works best with time-series data that shifts left as new points arrive.
     * Can be a boolean or an object with duration (in ms) for the slide animation.
     */
    streaming?: boolean | { duration?: number };

    /**
     * Curve of spline drawn. Imported via d3-shape.
     *
     * @example
     * import { curveNatural } from 'd3-shape';
     * <Spline curve={curveNatural} />
     *
     * @type {CurveFactory | CurveFactoryLineOnly | undefined}
     */
    curve?: CurveFactory | CurveFactoryLineOnly;

    /**
     * Function to determine if a point is defined
     *
     * @example
     * <Spline defined={(d) => d.value !== null} />
     */
    defined?: Parameters<Line<any>['defined']>[0];

    /**
     * Marker to attach to both start and end points of the line
     */
    marker?: MarkerOptions;

    /**
     * Marker to attach to the middle point of the line
     */
    markerMid?: MarkerOptions;

    /**
     * Marker to attach to the start point of the line
     */
    markerStart?: MarkerOptions;

    /**
     * Marker to attach to the end point of the line
     */
    markerEnd?: MarkerOptions;

    /**
     * Add additional content at the start of the line.
     *
     * Receives `{ point: DOMPoint; value: { x: number; y: number } }` as a snippet prop.
     */
    startContent?: Snippet<[{ point: DOMPoint; value: { x: number; y: number } }]>;

    /**
     * Add additional content at the end of the line.
     *
     * Receives `{ point: DOMPoint; value: { x: number; y: number } }` as a snippet prop.
     */
    endContent?: Snippet<[{ point: DOMPoint; value: { x: number; y: number } }]>;

    /**
     * A reference to the `<path>` element.
     *
     * @bindable
     */
    pathRef?: SVGPathElement;

    motion?: MotionProp;
  } & CommonStyleProps;

  export type SplineProps = SplinePropsWithoutHTML &
    Without<SVGAttributes<SVGPathElement>, SplinePropsWithoutHTML>;
</script>

<script lang="ts">
  import { draw as _drawTransition } from 'svelte/transition';
  import { cubicInOut } from 'svelte/easing';
  import { merge } from 'lodash-es';
  import { untrack } from 'svelte';

  import { line as d3Line, lineRadial } from 'd3-shape';
  import { interpolatePath } from 'd3-interpolate-path';
  import { max } from 'd3-array';
  import { cls } from '@layerstack/tailwind';

  import Group from './Group.svelte';
  import { isScaleBand } from '../utils/scales.svelte.js';
  import { flattenPathData } from '../utils/path.js';
  import { registerCanvasComponent } from './layout/Canvas.svelte';
  import { renderPathData, type ComputedStylesOptions } from '$lib/utils/canvas.js';
  import { getRenderContext } from './Chart.svelte';
  import MarkerWrapper from './MarkerWrapper.svelte';
  import { getChartContext } from './Chart.svelte';
  import { createKey } from '$lib/utils/key.svelte.js';
  import { createId } from '$lib/utils/createId.js';

  const ctx = getChartContext();

  const uid = $props.id();

  let {
    data,
    pathData,
    x,
    y,
    motion,
    draw,
    streaming = false,
    curve,
    defined,
    fill,
    stroke,
    strokeWidth,
    fillOpacity,
    class: className,
    marker,
    markerStart: markerStartProp,
    markerMid: markerMidProp,
    markerEnd: markerEndProp,
    startContent,
    endContent,
    opacity,
    pathRef: pathRefProp = $bindable(),
    ...restProps
  }: SplineProps = $props();

  const streamingEnabled = $derived(!!streaming);
  const streamingDuration = $derived(
    typeof streaming === 'object' && streaming.duration ? streaming.duration : 300
  );

  let pathRef = $state<SVGPathElement>();

  $effect.pre(() => {
    pathRefProp = pathRef;
  });

  const markerStart = $derived(markerStartProp ?? marker);
  const markerMid = $derived(markerMidProp ?? marker);
  const markerEnd = $derived(markerEndProp ?? marker);

  const markerStartId = $derived(markerStart ? createId('marker-start', uid) : '');
  const markerMidId = $derived(markerMid ? createId('marker-mid', uid) : '');
  const markerEndId = $derived(markerEnd ? createId('marker-end', uid) : '');

  function getScaleValue(
    data: any,
    scale: typeof ctx.xScale | typeof ctx.yScale,
    accessor: Function
  ) {
    let value = accessor(data);

    if (Array.isArray(value)) {
      value = max(value);
    }

    if (scale.domain().length) {
      // If scale is defined with domain, map value
      return scale(value);
    } else {
      // Use raw value
      return value;
    }
  }

  const xAccessor = $derived(x ? accessor(x) : ctx.x);
  const yAccessor = $derived(y ? accessor(y) : ctx.y);

  const xOffset = $derived(isScaleBand(ctx.xScale) ? ctx.xScale.bandwidth() / 2 : 0);
  const yOffset = $derived(isScaleBand(ctx.yScale) ? ctx.yScale.bandwidth() / 2 : 0);

  const extractedTween = extractTweenConfig(motion);

  const tweenedOptions: ResolvedMotion | undefined = extractedTween
    ? {
        type: extractedTween.type,
        options: { interpolate: interpolatePath, ...extractedTween.options },
      }
    : undefined;

  // In streaming mode, disable tweening to prevent vertical morphing
  const effectiveTweenedOptions = $derived(streamingEnabled ? undefined : tweenedOptions);

  /** Provide initial `0` horizontal baseline and initially hide/untrack scale changes so not reactive (only set on initial mount) */
  function defaultPathData() {
    if (!tweenedOptions) {
      // If not tweened, return empty string (faster initial render)
      return '';
    } else if (pathData) {
      // Flatten all `y` coordinates of pre-defined `pathData`
      return flattenPathData(pathData, Math.min(ctx.yScale(0) ?? ctx.yRange[0], ctx.yRange[0]));
    } else if (ctx.config.x) {
      // Only use default line if `x` accessor is defined (cartesian chart)
      const path = ctx.radial
        ? lineRadial()
            .angle((d) => ctx.xScale(xAccessor(d)) + 0) // Never apply xOffset (LineChart radar, BarChart radial, ...)?

            .radius((d) => Math.min(ctx.yScale(0), ctx.yRange[0]))
        : d3Line()
            .x((d) => ctx.xScale(xAccessor(d)) + xOffset)
            .y((d) => Math.min(ctx.yScale(0), ctx.yRange[0]));

      path.defined(defined ?? ((d) => xAccessor(d) != null && yAccessor(d) != null));

      if (curve) path.curve(curve);

      return path(data ?? ctx.data);
    }
  }

  const d = $derived.by(() => {
    const path = ctx.radial
      ? lineRadial()
          .angle((d) => getScaleValue(d, ctx.xScale, xAccessor) + 0) // Never apply xOffset (LineChart radar, BarChart radial, ...)?

          .radius((d) => getScaleValue(d, ctx.yScale, yAccessor) + yOffset)
      : d3Line()
          .x((d) => getScaleValue(d, ctx.xScale, xAccessor) + xOffset)
          .y((d) => getScaleValue(d, ctx.yScale, yAccessor) + yOffset);

    path.defined(defined ?? ((d) => xAccessor(d) != null && yAccessor(d) != null));
    if (curve) path.curve(curve);

    return pathData ?? path(data ?? ctx.data) ?? '';
  });

  const tweenedState = createMotion(defaultPathData(), () => d, tweenedOptions);

  // Track path states for streaming animations
  let currentPath = $state('');
  let previousPath = $state<string | undefined>();
  let outgoingPath = $state<string | undefined>();
  let incomingOffset = $state(0);
  let outgoingOffset = $state(0);
  let incomingTransition = $state(false);
  let outgoingTransition = $state(false);
  let isAnimating = $state(false);
  let cleanupTimeout: number | undefined;

  // Override tweened state in streaming mode to use managed streaming paths
  const pathToRender = $derived(streamingEnabled ? currentPath || d : tweenedState.current);
  const outgoingPathToRender = $derived(streamingEnabled ? outgoingPath : undefined);

  // Keep the latest path values in sync with streaming state
  $effect(() => {
    const nextPath = d ?? '';

    if (!streamingEnabled) {
      currentPath = nextPath;
      previousPath = nextPath;
      outgoingPath = undefined;
      incomingOffset = 0;
      outgoingOffset = 0;
      incomingTransition = false;
      outgoingTransition = false;
      isAnimating = false;
      if (cleanupTimeout !== undefined) {
        if (typeof window !== 'undefined') {
          window.clearTimeout(cleanupTimeout);
        }
        cleanupTimeout = undefined;
      }
      return;
    }

    if (currentPath === '') {
      currentPath = nextPath;
      previousPath = nextPath;
      return;
    }

    if (nextPath !== currentPath) {
      previousPath = currentPath;
      currentPath = nextPath;
    }
  });

  // Streaming animation state
  let prevDomainValue: any;
  let animationFrameId: number | undefined;

  // Debug logging for streaming offsets
  $effect(() => {
    if (streamingEnabled && isAnimating) {
      console.log('[Streaming] Offsets -> incoming:', incomingOffset, 'outgoing:', outgoingOffset);
    }
  });

  // Watch for domain changes and trigger animation
  $effect(() => {
    if (!streamingEnabled) {
      untrack(() => {
        prevDomainValue = undefined;
        incomingOffset = 0;
        outgoingOffset = 0;
        incomingTransition = false;
        outgoingTransition = false;
        outgoingPath = undefined;
        isAnimating = false;
        if (animationFrameId !== undefined) {
          cancelAnimationFrame(animationFrameId);
          animationFrameId = undefined;
        }
        if (cleanupTimeout !== undefined) {
          if (typeof window !== 'undefined') {
            window.clearTimeout(cleanupTimeout);
          }
          cleanupTimeout = undefined;
        }
      });
      return;
    }

    const domain = ctx.xScale.domain();
    
    // Only proceed if domain is valid
    if (!domain || domain.length !== 2) {
      console.log('[Streaming] Invalid domain:', domain);
      return;
    }

    const domainStart = domain[0];
    
    // Check if domain has shifted
    if (prevDomainValue !== undefined && prevDomainValue !== domainStart) {
      const shift = ctx.xScale(domainStart) - ctx.xScale(prevDomainValue);

      console.log('[Streaming] Domain shifted:', {
        prevDomainValue,
        domainStart,
        shift,
        streamingDuration,
      });

      if (Math.abs(shift) > 0.1 && currentPath) {
        // Cancel any pending animation
        if (animationFrameId !== undefined) {
          cancelAnimationFrame(animationFrameId);
          animationFrameId = undefined;
        }
        if (cleanupTimeout !== undefined) {
          if (typeof window !== 'undefined') {
            window.clearTimeout(cleanupTimeout);
          }
          cleanupTimeout = undefined;
        }

        // Prepare outgoing and incoming paths without transitions
        untrack(() => {
          outgoingPath = previousPath ?? currentPath;
          incomingOffset = shift;
          outgoingOffset = 0;
          incomingTransition = false;
          outgoingTransition = false;
          isAnimating = true;
        });

        // Schedule animation to run over two frames for reliable transitions
        animationFrameId = requestAnimationFrame(() => {
          console.log('[Streaming] RAF 1 - enabling transitions');

          untrack(() => {
            incomingTransition = true;
            outgoingTransition = !!outgoingPath;
          });

          animationFrameId = requestAnimationFrame(() => {
            console.log('[Streaming] RAF 2 - animating offsets');

            untrack(() => {
              incomingOffset = 0;
              outgoingOffset = -shift;
            });

            if (typeof window !== 'undefined') {
              const duration = streamingDuration;
              cleanupTimeout = window.setTimeout(() => {
                untrack(() => {
                  outgoingPath = undefined;
                  outgoingOffset = 0;
                  incomingTransition = false;
                  outgoingTransition = false;
                  isAnimating = false;
                });
                cleanupTimeout = undefined;
              }, duration);
            } else {
              untrack(() => {
                outgoingPath = undefined;
                outgoingOffset = 0;
                incomingTransition = false;
                outgoingTransition = false;
                isAnimating = false;
              });
            }

            animationFrameId = undefined;
          });
        });

        untrack(() => {
          prevDomainValue = domainStart;
        });

        return; // Early return to avoid updating prevDomainValue again
      }
    }
    
    // Update previous value (untrack to avoid triggering effect)
    untrack(() => {
      prevDomainValue = domainStart;
    });
  });

  const drawTransition = $derived(draw ? _drawTransition : () => ({}));

  let key = $state(Symbol());

  const renderCtx = getRenderContext();

  function render(
    ctx: CanvasRenderingContext2D,
    styleOverrides: ComputedStylesOptions | undefined
  ) {
    renderPathData(
      ctx,
      pathToRender,
      styleOverrides
        ? merge({ styles: { strokeWidth } }, styleOverrides)
        : {
            styles: { fill, fillOpacity, stroke, strokeWidth, opacity },
            classes: cls('lc-spline-path', className),
          }
    );
  }

  // TODO: Use objectId to work around Svelte 4 reactivity issue (even when memoizing gradients)
  const fillKey = createKey(() => fill);
  const strokeKey = createKey(() => stroke);

  if (renderCtx === 'canvas') {
    registerCanvasComponent({
      name: 'Spline',
      render,
      events: {
        click: restProps.onclick,
        pointerenter: restProps.onpointerenter,
        pointermove: restProps.onpointermove,
        pointerleave: restProps.onpointerleave,
        pointerdown: restProps.onpointerdown,
        pointerover: restProps.onpointerover,
        pointerout: restProps.onpointerout,
        touchmove: restProps.ontouchmove,
      },
      deps: () => [
        fillKey.current,
        fillOpacity,
        strokeKey.current,
        strokeWidth,
        opacity,
        className,
        pathToRender,
      ],
    });
  }

  let startPoint = $state<DOMPoint | undefined>();

  const endPointDuration = $derived.by(() => {
    if (
      typeof draw === 'object' &&
      draw.duration !== undefined &&
      typeof draw.duration !== 'function'
    ) {
      return draw.duration;
    }
    return 800;
  });

  const endPoint = createControlledMotion<DOMPoint | undefined>(
    undefined,
    draw
      ? {
          type: 'tween',
          duration: () => endPointDuration,
          easing: typeof draw === 'object' && draw.easing ? draw.easing : cubicInOut,
          interpolate() {
            return (t: number) => {
              const totalLength = pathRef?.getTotalLength() ?? 0;
              const point = pathRef?.getPointAtLength(totalLength * t);
              return point;
            };
          },
        }
      : { type: 'none' }
  );

  $effect(() => {
    if (!startContent && !endContent) return;
    d;
    if (!pathRef || !pathRef.getTotalLength()) return;
    startPoint = pathRef.getPointAtLength(0);
    const totalLength = pathRef.getTotalLength();
    endPoint.target = pathRef.getPointAtLength(totalLength);
  });

  $effect(() => {
    if (!draw || streamingEnabled) return;
    // Anytime the path data changes, redraw (but not in streaming mode)
    [pathData, data, ctx.data];
    key = Symbol();
  });
</script>

{#if renderCtx === 'svg'}
  {#key key}
    {#if streamingEnabled && outgoingPathToRender}
      <path
        d={outgoingPathToRender}
        {...restProps}
        class={cls('lc-spline-path lc-spline-path--outgoing', className)}
        {fill}
        fill-opacity={fillOpacity}
        {stroke}
        stroke-width={strokeWidth}
        {opacity}
        marker-start={markerStartId ? `url(#${markerStartId})` : undefined}
        marker-mid={markerMidId ? `url(#${markerMidId})` : undefined}
        marker-end={markerEndId ? `url(#${markerEndId})` : undefined}
        aria-hidden="true"
        tabindex="-1"
        pointer-events="none"
        style:transform={`translateX(${outgoingOffset}px)`}
        style:transition={outgoingTransition ? `transform ${streamingDuration}ms ease-out` : undefined}
      />
    {/if}
    <path
      d={pathToRender}
      {...restProps}
      class={cls('lc-spline-path', className)}
      {fill}
      fill-opacity={fillOpacity}
      {stroke}
      stroke-width={strokeWidth}
      {opacity}
      marker-start={markerStartId ? `url(#${markerStartId})` : undefined}
      marker-mid={markerMidId ? `url(#${markerMidId})` : undefined}
      marker-end={markerEndId ? `url(#${markerEndId})` : undefined}
      in:drawTransition|global={typeof draw === 'object' ? draw : undefined}
      bind:this={pathRef}
      style:transform={streamingEnabled ? `translateX(${incomingOffset}px)` : undefined}
      style:transition={streamingEnabled && incomingTransition ? `transform ${streamingDuration}ms ease-out` : undefined}
    />
    <MarkerWrapper id={markerStartId} marker={markerStart} />
    <MarkerWrapper id={markerMidId} marker={markerMid} />
    <MarkerWrapper id={markerEndId} marker={markerEnd} />

    {#if startContent && startPoint}
      <Group x={startPoint.x} y={startPoint.y} class="lc-spline-g-start">
        {@render startContent({
          point: startPoint,
          value: {
            x: ctx.xScale?.invert?.(startPoint.x),
            y: ctx.yScale?.invert?.(startPoint.y),
          },
        })}
      </Group>
    {/if}

    {#if endContent && endPoint.current}
      <Group x={endPoint.current.x} y={endPoint.current.y} class="lc-spline-g-end">
        {@render endContent({
          point: endPoint.current,
          value: {
            x: ctx.xScale?.invert?.(endPoint.current.x),
            y: ctx.yScale?.invert?.(endPoint.current.y),
          },
        })}
      </Group>
    {/if}
  {/key}
{/if}

<style>
  @layer base {
    :global(:where(.lc-spline-path)) {
      --fill-color: none;
      --stroke-color: var(--color-surface-content, currentColor);
    }

    /* Svg | Canvas layers */
    :global(:where(.lc-layout-svg .lc-spline-path, svg.lc-spline-path):not([fill])) {
      fill: var(--fill-color);
    }
    :global(:where(.lc-layout-svg .lc-spline-path, svg.lc-spline-path):not([stroke])) {
      stroke: var(--stroke-color);
    }

    /* Html layers */
    :global(:where(.lc-layout-html .lc-spline-path):not([background-color])) {
      background-color: var(--fill-color);
    }
    :global(:where(.lc-layout-html .lc-spline-path):not([border-color])) {
      border-color: var(--stroke-color);
    }
  }
</style>
