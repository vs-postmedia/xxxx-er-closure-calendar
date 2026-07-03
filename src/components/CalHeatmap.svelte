<script>
    export let data = [];

    import { max } from 'd3-array';
    import { onMount, tick } from 'svelte';
    import CalHeatmap from 'cal-heatmap';
    import 'cal-heatmap/cal-heatmap.css';
    import Legend from 'cal-heatmap/plugins/Legend';
    import Tooltip from 'cal-heatmap/plugins/Tooltip';

    const legendLabel = 'Count of daily ER closures';
    const COL_GAP = 5;         // matches CSS gap
    const DOMAIN_PAD_H = 0;    // domain padding left(5) + right(5)
    const MAX_WEEKS = 7;        // max week-columns any month can have
    const MIN_CELL = 10;
    const MAGIC_NUMBER = 3      // to fit cells in small screens

    let cals = {};
    let containers = [];
    let wrapperEl;
    let years = [];

    $: years = Array.isArray(data) && data.length > 0
        ? [...new Set(data.map(d => +d.year))].sort()
        : [];

    $: if (Array.isArray(data) && data.length > 0 && years.length > 0) {
        tick().then(paintAllCals);
    }

    function cellSize() {
        if (!wrapperEl || years.length === 0) return 25;
        const totalGap = COL_GAP * (years.length - 1);
        const perColumn = (wrapperEl.clientWidth - totalGap) / (years.length);
        return Math.max(MIN_CELL, Math.floor((perColumn - DOMAIN_PAD_H) / MAX_WEEKS));
    }

    function destroyAll() {
        Object.values(cals).forEach(cal => { try { cal.destroy(); } catch (_) {} });
        cals = {};
    }

    function paintAllCals() {
        if (!Array.isArray(data) || data.length < 1 || years.length < 1) return;

        destroyAll();

        const size = cellSize() - MAGIC_NUMBER;
        const domainMax = max(data, d => +d['count']);

        years.forEach((year, i) => {
            const container = containers[i];
            if (!container) return;

            cals[year] = new CalHeatmap();
            const yearData = data.filter(d => +d.year === year);

            cals[year].paint({
                data: {
                    source: yearData,
                    x: 'date',
                    y: d => +d['count']
                },
                date: {
                    start: new Date(`${year}-01-01`)
                },
                domain: {
                    dynamicDimension: false,
                    label: {
                        height: 40,
                        offset: { x: 0, y: 0 },
                        position: 'top',
                        text: 'MMM',
                        textAlign: 'left'
                    },
                    padding: [0, 5, 0, 0],
                    type: 'month'
                },
                itemSelector: container,
                range: 12,
                scale: {
                    color: {
                        type: 'quantile',
                        scheme: 'Blues',
                        domain: [0, domainMax]
                    }
                },
                subDomain: {
                    type: 'xDay',
                    height: size,
                    width: size,
                    radius: 2,
                    label: size >= 14 ? 'D' : null
                },
                verticalOrientation: true
            },
            [
                ...(i === 0 ? [[Legend, { itemSelector: '#legend', label: legendLabel }]] : []),
                [Tooltip, {
                    text: function (date, n, dayjsDate) {
                        const label = n > 1 ? 'closures' : 'closure';
                        return (n ? `${n} emergency room ${label}` : 'No closures') + ' on ' + dayjsDate.format('ll');
                    }
                }]
            ]);
        });
    }

    onMount(() => {
        paintAllCals();

        let resizeTimer;
        const ro = new ResizeObserver(() => {
            clearTimeout(resizeTimer);
            resizeTimer = setTimeout(paintAllCals, 150);
        });
        if (wrapperEl) ro.observe(wrapperEl);

        return () => { ro.disconnect(); clearTimeout(resizeTimer); };
    });
</script>

<div id="calendars-wrapper" bind:this={wrapperEl}>
    {#each years as year, i}
        <div class="year-column">
            <h3 class="year-label">{year}</h3>
            <div bind:this={containers[i]}></div>
        </div>
    {/each}
</div>

<div id="legend"></div>

<style>
    #calendars-wrapper {
        display: flex;
        flex-direction: row;
        gap: 24px;
        align-items: flex-start;
        margin-top: 15px;
        width: 100%;
    }

    .year-column {
        flex: 1;
        min-width: 0;
    }

    .year-label {
        font-family: 'BentonSansCond-Regular';
        font-size: 1.1rem;
        margin: 0 0 4px 0;
    }

    #legend {
        margin-top: 16px;
    }

    :global(.ch-domain-text, #ch-tooltip-body) {
        font-family: 'BentonSansCond-Regular';
        font-size: 1.1rem;
    }
    :global(#ch-tooltip) {
        background-color: #fff;
        color: var(--black01);
    }
</style>
