<center>
<div style="text-align: center; border-style:solid; width:95%; padding: 2px">
<h1 style="font-size: 28px; text-align: center; font-weight: bold">INFO 250 - Information Visualization</h1>
<h2  style="font-size: 23px; text-align: center; font-weight: bold">——  Project 2  ——</h2>
<div  style="font-size: 20px; text-align: center; font-weight: bold">Team 2 </div>
<div  style="font-size: 20px; text-align: center; font-weight: bold">December 13, 2025 </div>
</div>
</center>
&nbsp;
<center>

Members: 

| Name      | Student ID  |Email|Roal|
|-------------|-------------|--|--|
| Qiao Ba  | | |leader|
| Zhizhuo Yu  | |||
|  Yaojie Tian | 320230942391|tianyj2023@lzu.edu.cn||

</center>


&nbsp;
<div  style="font-size: 23px; text-align:center; font-weight: bold">Abstract</div>  

---
<p style="text-align: justify;">
Effective population visualizations are essential for communicating future resource demands. This project examines an existing bar chart based on World Bank data that compares Asian population figures in 1995 and projected values for 2025. The original visualization relies on three-dimensional bars and inconsistent ordering, which hinders accurate comparison and obscures key growth patterns.

<p style="text-align: justify;">
We redesign the chart using established information visualization principles with a strong emphasis on accessibility and interpretability. A two-dimensional layout with consistent axes and clearer labeling replaces the original 3D design, while a color-blind–friendly palette is adopted to ensure readability for a wider range of users. In addition, an interactive geographic map of Asia is introduced to provide spatial context, along with interactive features such as tooltips and dynamic highlighting. Together, these design choices improve visual clarity, support precise comparison, and enable more inclusive exploration of population growth patterns and their implications for future food demand.

**Keywords: Population visualization, Chart redesign, Information visualization.election**. 





&nbsp;
# <span id='1'>1. Introduction</span>
---
<p style="text-align: justify;">
In today’s data-driven world, <strong>population projections</strong> play a vital role in planning for food security and resource management. Visualizations are often used to translate large-scale demographic data into accessible insights, yet poor design choices can undermine this goal.
</p>

<p style="text-align: justify;">
This project focuses on a <strong>population comparison chart</strong> derived from World Bank projections, which contrasts population levels in 1995 with estimates for 2025 across major Asian countries. Although visually engaging, the original chart’s use of three-dimensional bars, unclear ordering, and limited labeling makes it difficult to accurately compare countries or identify where population growth is most concentrated.

<p style="text-align: justify;">
To address these issues, we redesign the visualization as an <strong>interactive combination of a two-dimensional bar chart and an Asian choropleth map</strong>. And adopted a <strong>more vibrant and diverse color scheme to cater to the color blind population</strong>. The bar chart provides clear, consistently scaled comparisons, while the map adds geographic context. Linked interactions between the two views allow users to easily explore population patterns and better understand their implications for future food demand in Asia.

&nbsp;
<div style="text-align:center">
  <img src="origin.png" width="75%" height="60%" />
</div>
<p style="text-align:center;">Figure 1: The original chart</p>


# <span id='2'>2. Background and Challenges</span>
---
<p style="text-align: justify;">
  In recent decades, rapid population growth and demographic change have become central concerns for governments, researchers, and international organizations, particularly in relation to food security and resource planning. As population projections increasingly inform policy decisions, effective visualizations play a crucial role in translating large-scale demographic data into actionable insights. Within this context, we examine a widely cited bar chart derived from World Bank population projections that compares population figures from 1995 with projected values for 2025 across major Asian countries. Given the influence of these projections in academic and policy discussions, the clarity and accuracy of their visual representation are of particular importance.
&nbsp;
<p style="text-align: justify;">
  <strong>The visualization focuses on population changes in Asia across multiple countries</strong>, many of which are among the world’s largest consumers of rice. The chart presents population data for eleven major Asian countries, along with an aggregate total for Asia, using paired bars to represent 1995 and 2025 values. By juxtaposing historical and projected population figures, the original visualization aims to highlight both overall growth and differences in scale among countries, thereby motivating discussions around future food demand and agricultural production.
&nbsp;
<p style="text-align: justify;">
  However, the original chart suffers from several design limitations that reduce its effectiveness. The use of three-dimensional bars introduces perspective distortion, making it difficult to accurately compare bar heights across countries. In addition, the ordering of countries lacks a clear rationale, which obscures patterns of population concentration and growth. Smaller countries are visually compressed due to the wide range of values, further limiting meaningful comparison. Although color is used to distinguish years, the overall design does not sufficiently support precise reading or analytical exploration.
&nbsp;
<p style="text-align: justify;">
  To better understand these limitations, it is helpful to examine the visual structure of the original chart. The visualization consists of a single grouped bar chart in which each country is represented by two bars corresponding to different years. The bars extend upward from a shared baseline, with their heights encoding population size in millions. Country names are placed along the horizontal axis, while population values are mapped to the vertical axis. While this structure is conceptually straightforward, the added three-dimensional styling and lack of clear visual hierarchy undermine its interpretability.original using python.
&nbsp;
<p style="text-align: justify;">
  Recognizing these challenges, we identify the need for a redesigned visualization that emphasizes accurate comparison, clear ordering, and improved readability. Addressing these issues is essential for ensuring that population projections can be correctly interpreted and effectively used to inform discussions about future food demand and resource planning in Asia.
<p style="text-align: justify;">
&nbsp;
  After examining the composition and visual elements of the original population chart, we identify several critical issues that significantly reduce its effectiveness in communicating demographic information to the audience.

<table>
  <tr>
    <td><img src="1.png" width="75%" height="60%" alt="图1" width="300"></td>
    <td><img src="2.png" width="75%" height="60%" alt="图2" width="300"></td>
  </tr>
  <tr>
    <td><img src="3.png" width="75%" height="60%" alt="图3" width="300"></td>
    <td><img src="origin.png" width="75%" height="60%" alt="图4" width="300"></td>
  </tr>
</table>

   1. First, the **ordering of columns** in the original chart is inconsistent and lacks a clear logical rationale. Countries are not arranged by population size or growth magnitude, which makes it **difficult for viewers to perform direct horizontal comparisons or quickly identify population rankings across Asia**. As a result, users must repeatedly scan back and forth between bars to infer relative differences, increasing cognitive effort and reducing interpretability.
&nbsp;
   1. Second, the use of **three-dimensional cylindrical bars** introduces **perspective distortion** that can mislead viewers about actual population values. The perceived height and volume of the bars vary depending on viewing angle, which may exaggerate or understate differences between countries. This issue is particularly problematic for countries with smaller populations or lower growth rates, whose bars become **visually ambiguous and difficult to distinguish from one another**.
&nbsp;
  1. In addition, the **color scheme** of the original visualization is relatively **monotonous and lacks sufficient contrast**. When combined with three-dimensional rendering, darker colors further obscure smaller bars, making them **harder to perceive**. Moreover, the reliance on **red–blue color distinctions** reduces accessibility for viewers with color vision deficiencies, limiting the chart’s effectiveness for a broader audience. 
&nbsp;
  1. Finally, countries with **smaller population bases** are visually compressed due to the large numerical gap between total Asian population values and those of China and India. This compression, combined with **the absence of precise numeric labels**, prevents viewers from accurately identifying or comparing population figures for smaller countries. Consequently, important demographic details are lost, and the chart fails to support precise quantitative reading.

 
 Taken together, these issues highlight the need for a redesigned visualization that prioritizes consistent ordering, perceptual accuracy, accessible color encoding, and improved readability. Addressing these challenges is essential for ensuring that population change data can be clearly interpreted and meaningfully compared across Asian countries.

Due to the difficulty in distinguishing the numerical values in the original image, we searched the official website and obtained accurate values. Below is a display of our improved results





  

  

# <span id='3'>3. Improvement Process</span>
---  

Based on the issues identified in the original population visualization, we implement the following improvements to enhance clarity, accuracy, and interpretability.



+ **1. Reordering Countries by Population Size:**   
  In the original chart, countries are not **ordered according to population size**, which makes it difficult to intuitively compare population rankings across Asia. To address this issue, we **reorder the countries in the revised visualization** based on population magnitude in the bar chart displayed on the left. This consistent ordering allows viewers to **immediately perceive horizontal differences between countries and more easily identify relative population scales**.
&nbsp;
<div style="text-align:center"><img src='1-1.png' width="75%" height = "60%"></img></div>
<center>Figure 3: Step one</center>  

&nbsp;
+ **2.	Replacing 3D Bars and Adding Growth Labels and a Map:**   
  The three-dimensional cylindrical bars used in the original visualization **fail to clearly represent population differences**, particularly for countries with smaller populations or lower growth rates. To improve readability, we **replace the 3D bars with a two-dimensional bar chart** and initially consider adding **explicit Δ (growth) labels** for all countries to directly display population change over time. However, due to the uneven spacing and staggered layout of the bars, displaying all growth labels simultaneously would introduce visual clutter and reduce legibility.

  To address this limitation, we **redesign the growth annotation as an interactive feature**. Instead of permanently displaying Δ labels for every country, population change values are revealed through mouse interaction, allowing users to select or hover over a specific country to view its detailed growth information. This approach **preserves visual clarity while still providing precise, on-demand access to change data**.

  In addition, we incorporate **an interactive map of Asia**, which provides geographic context and helps viewers understand **how population changes are distributed spatially across the region**. Together, the interactive growth labels and the map support more **accurate comparison and exploratory analysis without overwhelming the viewer**.

&nbsp;
<div style="text-align:center"><img src='1-2.png' width="75%" height = "60%"></img></div>
<center>Figure 4: Step two</center>  

&nbsp;
+ **3. Improving Color Encoding and Accessibility:**   
  The original visualization relies on a **limited and low-contrast color scheme**, making small values difficult to distinguish and reducing accessibility for viewers with red–blue color vision deficiencies. In the redesigned visualization, we adopt a **more diverse and vivid color palette** in combination with the map view.
  **Color intensity increases with the magnitude of population change, guiding viewers’ attention to more significant trends**. 
  
  When population values are too small to be easily distinguished in the bar chart, users can **hover over a country on the map to access detailed information**, further supporting precise data interpretation.
&nbsp;
<div style="text-align:center"><img src='1-3.png' width="75%" height = "60%"></img></div>
<center>Figure 5: Step three</center>  

&nbsp;
+ **4. Enhancing Data Precision and Label Readability through Interaction:**    
  The original chart does not provide **exact population values** for each country and time point, limiting its usefulness for detailed analysis. To address this limitation, we add **precise numeric values** and **enable interactive tooltips** that allow users to retrieve detailed data by hovering over specific elements. 

  Furthermore, the original design requires viewers to **tilt their heads to read country labels**, which should be avoided in effective visualization design. To improve label readability, we **adopt a horizontal bar chart layout, allowing country names to be displayed horizontally and read comfortably**. In addition, compared with the original chart, we **replace full country names with standardized abbreviations** throughout the visualization. This change **reduces label length, minimizes visual clutter, and helps maintain a clean and consistent layout, especially when displaying multiple countries simultaneously**.
&nbsp;
<div style="text-align:center"><img src='1-4.png' width="75%" height = "60%"></img></div>
<center>Figure 6: Final edition</center>  


After these improvements, the population data is presented in a clearer and more structured manner, allowing viewers to more easily compare countries and identify population trends. The redesigned visualization reveals patterns and regional differences that were difficult to perceive in the original chart, enabling new insights into population growth and its implications across Asia.

&nbsp;
# <span id='4'> 4.Improved Visualization Exploration</span>
---  

The improved visualization presents population data for China, India, Indonesia, Bangladesh, Vietnam, Thailand, Myanmar, Japan, the Philippines, the Republic of Korea, Pakistan, and Asia as a whole, comparing values from 1995 and 2025. Population figures are encoded through a reordered bar chart and an interactive map, where larger values indicate higher population levels. This design allows viewers to clearly observe both absolute population size and changes over time.

&nbsp;
**(1) Which countries dominate Asia’s population growth?**  
  From the revised visualization, it is immediately apparent that **China and India dominate Asia’s population landscape in both 1995 and 2025**. China’s population increases from approximately 1.2 billion to 1.45 billion, while India shows an even larger growth from 950 million to 1.35 billion, narrowing the gap between the two countries. Together, **these two nations account for a substantial share of Asia’s total population increase**.
  
  In contrast, countries such as **Indonesia, Vietnam, and Thailand exhibit more moderate growth**, while **Japan’s population growth remains relatively limited**, highlighting different demographic trajectories within the region.


&nbsp;
**(2) Population change patterns across countries**  
  Shifting attention to population growth over time, the visualization reveals clear differences in growth magnitude across countries. **Myanmar, Pakistan, and Bangladesh show noticeable increases relative to their 1995 population sizes, indicating faster growth rates compared to some more developed economies**.

  Meanwhile, **countries with smaller population bases—such as the Philippines and the Republic of Korea—experience growth that is modest in absolute terms** and would be difficult to perceive in the original visualization. The redesigned chart, supported by explicit numeric labels and interactive tooltips, makes these differences more visible and comparable.
&nbsp;

**(3) Regional perspective: Asia as a whole?**  
  Looking at the aggregate level, **Asia’s total population grows from approximately 2.7 billion in 1995 to 3.8 billion in 2025**, an increase of more than one billion people. This substantial growth provides important context for interpreting country-level changes. While some nations contribute only marginally to the total increase, others—particularly China and India—drive the majority of regional population expansion.

  The integration of the geographic map further reinforces this insight by situating population growth within its spatial context, helping viewers understand where demographic pressures are most concentrated across Asia.
&nbsp;

**(4) Are population trends uniform across Asia?** 
  The visualization makes it clear that **population growth in Asia is highly uneven**. Large countries with already substantial populations continue to grow in absolute terms, while smaller countries experience growth that is significant proportionally but less visible without precise labeling. This highlights the importance of combining **ordered bar charts, exact values, and interactive exploration** to avoid misleading impressions caused by scale differences.

  Overall, the improved visualization enables a more nuanced understanding of population change, revealing both dominant contributors to regional growth and subtler trends among smaller countries that were obscured in the original chart.

&nbsp;
# <span id='5'> 5. Conclusion and Future Direction</span>
---  

  This paper demonstrates how to optimize a problematic visualization to better help us understand data. It provides a detailed explanation of the improvement process, guiding readers through the key considerations and relevant techniques when creating visualizations. Additionally, the paper compares the improved visualization with the original, highlighting how the changes make it easier to uncover insights that were difficult to detect in the original version. Through this process, the paper indirectly emphasizes the importance of visualization in data science and other fields, underscoring the value of scientifically designed visualizations for effectively conveying information and facilitating deeper analysis.  

&nbsp;
# <span id='6'> 6. Community Achievement Display </span>
---  

We have also shared this article with the knowledge community for everyone to learn from.

https://mp.weixin.qq.com/s/QbLURtBjK2AU5QhI6P-T8g
