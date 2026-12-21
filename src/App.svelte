<script>
  import { charts } from './examples.js';
</script>

<div class="vjs-scatter-bubble-chart">
  {#each charts as chart, index}<div class="vjs-chart-example">
      <div class="vjs-chart-example-title">{chart.desc}</div>
      {#if chart.comments}<div class="vjs-chart-example-comments">{chart.comments}</div>{/if}<chart.component
        className="vjs-chart-example-container"
        options={chart.config}
        url={chart.config.url}
        data={chart.config.data}
      />
    </div>{/each}
</div>
