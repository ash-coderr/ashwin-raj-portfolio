
| [Home Page](./) | [Data Viz Examples](dataviz-examples) | [Critique by Design](critique-by-design) | [Final Project I](final-project-part-one) | [Final Project II](final-project-part-two) | [Final Project III](final-project-part-three) |

# Data Visualization Examples

This page highlights three Tableau visualizations that use different approaches to communicate data. Each example shows how choices such as color, layout, and chart type can make complex information easier to understand.

---

## 1. Government Debt Across the Globe

**Visualization type:** Heatmap

This heatmap compares government debt as a percentage of GDP across different countries and years. The blue-to-orange color scale makes it easy to identify countries with relatively low or high debt levels without having to examine every number. I like how it displays a large amount of data in one place while still allowing comparisons across countries and over time.

<div class="tableauPlaceholder" id="viz1793659100047" style="position:relative">
  <noscript>
    <a href="https://public.tableau.com/views/GovernmentDebtsAcrosstheGlobe/Debt_Heatmap">
      <img alt="Government Debt Heatmap" src="https://public.tableau.com/static/images/Go/GovernmentDebtsAcrosstheGlobe/Debt_Heatmap/1_rss.png" style="border:none" />
    </a>
  </noscript>
  <object class="tableauViz" style="display:none;">
    <param name="host_url" value="https%3A%2F%2Fpublic.tableau.com%2F" />
    <param name="embed_code_version" value="3" />
    <param name="site_root" value="" />
    <param name="name" value="GovernmentDebtsAcrosstheGlobe/Debt_Heatmap" />
    <param name="tabs" value="no" />
    <param name="toolbar" value="yes" />
    <param name="static_image" value="https://public.tableau.com/static/images/Go/GovernmentDebtsAcrosstheGlobe/Debt_Heatmap/1.png" />
    <param name="animate_transition" value="yes" />
    <param name="display_static_image" value="yes" />
    <param name="display_spinner" value="yes" />
    <param name="display_overlay" value="yes" />
    <param name="display_count" value="yes" />
    <param name="language" value="en-US" />
  </object>
</div>

[View on Tableau Public](https://public.tableau.com/views/GovernmentDebtsAcrosstheGlobe/Debt_Heatmap)

---

## 2. Is America's Debt Growing Faster Than Its Economy?

**Visualization type:** Time-series comparison

This visualization explores how U.S. government debt changed relative to the size of the economy between 2000 and 2019. Rather than looking at debt in isolation, it uses debt as a percentage of GDP to provide more context. I find this approach useful because it helps explain whether debt is growing faster than the economy, rather than simply showing that debt is increasing.

<div class="tableauPlaceholder" id="viz1795919505763" style="position:relative">
  <noscript>
    <a href="https://public.tableau.com/views/AmericasDebtin21stCentury/IsAmericasDebtGrowingFasterThanItsEconomy">
      <img alt="Is America's Debt Growing Faster Than Its Economy?" src="https://public.tableau.com/static/images/Am/AmericasDebtin21stCentury/IsAmericasDebtGrowingFasterThanItsEconomy/1_rss.png" style="border:none" />
    </a>
  </noscript>
  <object class="tableauViz" style="display:none;">
    <param name="host_url" value="https%3A%2F%2Fpublic.tableau.com%2F" />
    <param name="embed_code_version" value="3" />
    <param name="site_root" value="" />
    <param name="name" value="AmericasDebtin21stCentury/IsAmericasDebtGrowingFasterThanItsEconomy" />
    <param name="tabs" value="no" />
    <param name="toolbar" value="yes" />
    <param name="static_image" value="https://public.tableau.com/static/images/Am/AmericasDebtin21stCentury/IsAmericasDebtGrowingFasterThanItsEconomy/1.png" />
    <param name="animate_transition" value="yes" />
    <param name="display_static_image" value="yes" />
    <param name="display_spinner" value="yes" />
    <param name="display_overlay" value="yes" />
    <param name="display_count" value="yes" />
    <param name="language" value="en-US" />
  </object>
</div>

[View on Tableau Public](https://public.tableau.com/views/AmericasDebtin21stCentury/IsAmericasDebtGrowingFasterThanItsEconomy)

---

## 3. Which Species Cause the Most Human Deaths?

**Visualization type:** Comparative dashboard

This visualization compares estimated human deaths caused by 21 different animal categories, ranging from mosquitoes to sharks. What I find interesting is how it challenges common assumptions about which animals are actually the most dangerous. By putting the estimates side by side, the visualization makes differences in scale easier to understand and helps draw attention to risks that people might otherwise overlook.

<div class="tableauPlaceholder" id="viz1795919526823" style="position:relative">
  <noscript>
    <a href="https://public.tableau.com/views/MakeoverMonday_17944571145620/Dashboard1">
      <img alt="Which Species Cause the Most Human Deaths?" src="https://public.tableau.com/static/images/Ma/MakeoverMonday_17944571145620/Dashboard1/1_rss.png" style="border:none" />
    </a>
  </noscript>
  <object class="tableauViz" style="display:none;">
    <param name="host_url" value="https%3A%2F%2Fpublic.tableau.com%2F" />
    <param name="embed_code_version" value="3" />
    <param name="site_root" value="" />
    <param name="name" value="MakeoverMonday_17944571145620/Dashboard1" />
    <param name="tabs" value="no" />
    <param name="toolbar" value="yes" />
    <param name="static_image" value="https://public.tableau.com/static/images/Ma/MakeoverMonday_17944571145620/Dashboard1/1.png" />
    <param name="animate_transition" value="yes" />
    <param name="display_static_image" value="yes" />
    <param name="display_spinner" value="yes" />
    <param name="display_overlay" value="yes" />
    <param name="display_count" value="yes" />
    <param name="language" value="en-US" />
  </object>
</div>

[View on Tableau Public](https://public.tableau.com/views/MakeoverMonday_17944571145620/Dashboard1)

---

## What I Learned From These Examples

These visualizations show that there is no single best way to present data. The heatmap works well for comparing many countries over time, the debt visualization provides context for understanding economic trends, and the animal dashboard makes differences between categories easier to see.

My main takeaway is that a good visualization should do more than display numbers. It should help the audience quickly understand what matters and why.

<script type="text/javascript">
(function () {
  var vizContainers = document.querySelectorAll('.tableauPlaceholder');

  vizContainers.forEach(function (container) {
    var viz = container.querySelector('object');
    if (!viz) return;

    viz.style.width = '100%';

    if (container.id === 'viz1795919526823') {
      viz.style.height = '850px';
    } else {
      viz.style.height = Math.max(550, container.offsetWidth * 0.75) + 'px';
    }
  });

  var scriptElement = document.createElement('script');
  scriptElement.src = 'https://public.tableau.com/javascripts/api/viz_v1.js';
  document.body.appendChild(scriptElement);
})();
</script>
