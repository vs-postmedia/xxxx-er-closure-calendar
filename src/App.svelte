<script>
    // COMPONENTS
    import { onMount } from 'svelte';
    import { csvParse } from 'd3-dsv';
    import CalHeatmap from "$components/CalHeatmap.svelte";
    // import TextColumn from "$components/TextColumn.svelte";

    

    // DATA 
    const dataUrl = 'https://vs-postmedia-data.sfo2.digitaloceanspaces.com/misc/er-closures.csv';

    // VARIABLES
    let data;

    async function fetchData(url) {
        const resp = await fetch(url);
        const text = await resp.text();
        return csvParse(text);
    }

    async function init() {
        // fetch remote data
        data = await fetchData(dataUrl);
    }

    onMount(init);
</script>

<header>
    <h1>Nearly 2,700 ER closures in three years</h1>
    <!-- <p class="subhead">Visit <a href="https://kit.svelte.dev">kit.svelte.dev</a> to read the documentation</p> -->
</header>

<main>
    <div id="chart-container"> 
        <!-- <TextColumn /> -->
        <CalHeatmap 
            data={data}
        />
    </div>
</main>

<footer>
    <p class="note">NOTE: XXX.</p>
    <div class="bottom-row">
        <p class="source">Source: B.C. Ministy of Health</p>
        <div style='width:100%!;margin-top:4px!important;text-align:right!important;'><a class='flourish-credit' href='https://public.flourish.studio/visualisation/20405301/?utm_source=embed&utm_campaign=visualisation/20405301' target='_top' style='text-decoration:none!important'><img alt='Made with Flourish' src='https://public.flourish.studio/resources/made_with_flourish.svg' style='width:105px!important;height:16px!important;border:none!important;margin:0!important;'></a></div>
    </div>
</footer>
  
<style>
    @import '$css/normalize.css';
    @import '$css/fonts.css';
    @import '$css/colors.css';
    @import '$css/app.css';

    header {
		margin-bottom: 2rem;
	}
	header > h1 {
        line-height: 1.3;
		text-align: center;
	}
    footer .bottom-row {
        display: flex;
        justify-content: space-between;
    }

    #chart-container {
        display: flex;
        justify-content: space-between;
    }
</style>
