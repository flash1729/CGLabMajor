# 📄 MAJOR LAB EXAM REPORT

| **Metadata** | **Details** |
| :--- | :--- |
| **Subject** | Interactive Data Visualization & Computer Graphics |
| **Topic** | Delhi Air Quality Crisis Monitor: November 2025 |
| **Date** | November 21, 2025 |

---

## 1. EXECUTIVE SUMMARY

This project implements a comprehensive **"Situation Room" dashboard** to analyze the severe air quality degradation experienced in Delhi during November 2025. By leveraging **Python** and the **Plotly** graphics library, raw environmental data was transformed into interactive visual intelligence. 

The report focuses on the **"Double Spike" phenomenon** observed between **Nov 11–13** and **Nov 19–20**, utilizing advanced Computer Graphics (CG) techniques to render 3D geospatial data, temporal heatmaps, and health impact gauges.

---

## 2. VISUAL ANALYSIS & FINDINGS

### 2.1. The Crisis Dashboard: Geospatial 3D Topography
The primary visualization interface acts as a central monitoring hub. It integrates a 3D geospatial map, source attribution metrics, and a timeline of the November crisis.

![Dashboard View](https://github.com/flash1729/CGLabMajor/raw/main/Screenshot%202025-11-21%20at%2012.12.36%E2%80%AFPM.png)

> **Analysis:** The 3D map utilizes **height extrusion** to represent toxicity. Industrial clusters (such as *Wazirpur*) appear as towering pillars of pollution, visually distinguishing them from relatively cleaner zones like *Lodhi Road*.

> **Findings:** The source composition (Donut Chart) reveals that **vehicular emissions** and **road dust** were the primary drivers of the pollution spike, while the trend line highlights the sharp escalation into the "Hazardous" zone mid-month.

***

### 2.2. Seasonal Density: The "Smog Calendar"
To understand if this crisis was an anomaly or a pattern, a temporal heatmap matrix was generated for the entire year of 2025.

![Heatmap Calendar](https://github.com/flash1729/CGLabMajor/raw/main/newplot%20(1).png)

> **Analysis:** This visualization applies a **color transfer function** where Green indicates safe air and Dark Red indicates hazardous conditions.

> **Findings:** The heatmap reveals a distinct **"Bookend Effect."** Severe pollution is strictly concentrated in the winter months (January and November/December), while the mid-year monsoon period (July–September) remains a "Green Zone," confirming the strong correlation between weather patterns and AQI.

***

### 2.3. Pollutant Correlation: PM2.5 vs. PM10
This multivariate analysis explores the relationship between fine particles (PM2.5), which enter the bloodstream, and coarse particles (PM10), which impact the lungs.

![Bubble Chart](https://github.com/flash1729/CGLabMajor/raw/main/newplot.png)

> **Analysis:** The chart plots PM2.5 on the Y-axis against time, with bubble size representing the PM10 load and color representing the AQI category.

> **Findings:** The clustering of large, dark red/purple bubbles in the top right corner (November) indicates a **dangerous synergistic effect** where both fine and coarse particles exceeded safety limits by over 800% simultaneously.

***

### 2.4. Diurnal Cycle: Hourly Exposure Risk
A granular analysis of the daily pollution cycle was conducted to identify safe windows for ventilation.

![Hourly Chart](https://github.com/flash1729/CGLabMajor/raw/main/newplot%20(2).png)

> **Analysis:** The curve visualizes the average hourly AQI during November. Vertical regions highlight specific high-risk and low-risk timeframes.

> **Findings:** The data exhibits a **"U-Shaped" pattern**. Toxicity peaks between 06:00 AM and 09:00 AM (Temperature Inversion) and again at night. The visualization clearly demonstrates that the **only safe window for opening windows is between 02:00 PM and 04:00 PM**.

***

### 2.5. Health Impact Gauge: Cigarette Equivalence
To communicate the severity of the crisis to non-technical stakeholders, the PM2.5 concentration was converted into an equivalent number of cigarettes smoked.
*Conversion: 22 µg/m³ ≈ 1 cigarette.*

![Gauge Chart](https://github.com/flash1729/CGLabMajor/raw/main/newplot%20(3).png)

> **Analysis:** This gauge uses a **metaphorical mapping technique** to translate abstract environmental data into a tangible health risk.

> **Findings:** On the peak day of the crisis (Nov 12), the air quality was so toxic that breathing for 24 hours was equivalent to smoking **25.99 cigarettes**, highlighting the immediate danger to public health.

---

## 3. COMPUTER GRAPHICS TECHNIQUES IMPLEMENTED

To build this visualization suite, the following Computer Graphics principles were applied:

1.  **Coordinate Transformation & 3D Projection:**
    *   In the geospatial dashboard, spherical coordinates (Latitude/Longitude) were mapped to a Cartesian grid. The Z-axis was utilized to represent the magnitude of the AQI, physically extruding the data points to create a 3D "pollution landscape."

2.  **Color Mapping & Transfer Functions:**
    *   Perceptually uniform color scales (`RdYlGn` and `RdPu`) were used as transfer functions to map scalar data values to RGB colors. This utilized pre-attentive processing, allowing the user to instantly recognize "Hazardous" zones (Deep Red/Purple) without reading numerical labels.

3.  **Geometric Primitives & Glyphs:**
    *   The Bubble Chart employed "Glyphs," where the radius of the circle was used to encode a third dimension of data (PM10 concentration) onto a 2D plane.
    *   The Gauge Chart utilized angular mapping to translate linear data into a rotational visualization.

4.  **Layering & Alpha Blending:**
    *   In the Hourly Cycle chart, semi-transparent alpha blending was used for the "Risk Zones" (Red/Green overlays) to highlight specific time regions without occluding the underlying data trend line.

---

## 4. SOCIAL UTILITY & REAL-WORLD IMPACT

This project demonstrates significant social utility in the context of urban decision-making:

*   **Public Awareness (Risk Communication):** The *Cigarette Gauge* and *Hourly Cycle* charts translate complex atmospheric physics into simple behavioral advice (e.g., "Don't jog at 7 AM"). This empowers citizens to take immediate protective measures.
*   **Hyper-Local Policy Making:** The *3D Map* moves beyond city-wide averages, allowing authorities to identify specific hyper-local hotspots (like Wazirpur) for targeted deployment of anti-smog guns.
*   **Scientific Source Attribution:** The dashboard separates vehicular emissions from farm fires, providing the government with data-backed justification for enforcing traffic restrictions (GRAP-4) during critical spikes.
