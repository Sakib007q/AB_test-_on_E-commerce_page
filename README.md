# A/B Test Analysis — E-Commerce Conversion Rate

##  Project Overview

This project evaluates the results of an A/B test conducted by an e-commerce client who introduced a new web page to boost user conversion rates. Using statistical analysis and data visualization, the project determines whether the new page outperforms the existing one — and provides a clear, data-backed recommendation for the business.

Tools used include **Excel** for data processing, pivot analysis, and hypothesis testing, along with **statistical z-testing** to validate findings.

<br>

##  Problem Statement

An e-commerce company redesigned its landing page to increase the number of users purchasing their product (conversion rate). The business question: **Does the new page actually convert better than the old one?**

The answer matters because deploying an underperforming page could silently cost the company revenue across thousands of daily visitors in its key markets — the US, UK, and Canada.

<br>

## Tools & Technologies

| Category       | Tools                        |
|----------------|------------------------------|
| Data Handling  | Microsoft Excel, Pivot Tables |
| Statistics     | Z-Test (Two Sample for Means) |
| Visualization  | Excel Charts                 |
| Reporting      | Word Document, PDF           |

<br>


## Key Insights

- The **old page has a higher overall conversion rate** — the difference is ~0.17% in favor of the old page across ~294,000 total sessions.
- In the **US (largest market)**, the old page converted 12,455 users vs. 12,226 for the new page — a clear edge for the incumbent.
- In the **UK**, the new page performed marginally better (4,439 vs. 4,414), but the gap is negligible.
- In **Canada**, the old page again outperformed (870 vs. 833).
- The **z-test p-value is 0.963** (two-tail), far above the 0.05 significance threshold — meaning the observed difference is **not statistically significant** and likely due to random variation.

<br>

## Visualizations

### Total Conversion Rate Across Pages
![Total CR across Pages](Across_pages.png)

*The new page and old page show nearly identical total conversions (17,498 vs. 17,739), with the old page holding a slight lead.*
<br>

### Country-Wise Conversion Comparison
![Country wise pages CR](country_wise.png)

*The US dominates total conversions. In every major market, the old page either matches or outperforms the new page.*
<br>

### Report Sheet Overview
![Report Sheet](report_sheet.png)

*Full Excel report sheet showing pivot tables, charts, and z-test results side by side.*
<br>

### Z-Test: Two Sample for Means
![Z-Test Results](Z_test.png)

*The z-score of -0.047 and p-value of 0.963 confirm no statistically significant difference between the two pages.*

<br>

## Results & Conclusion

The A/B test results show the new page **does not outperform** the existing page in terms of conversion rate. The old page maintains a slightly higher conversion rate overall, particularly in the US market which contributes the largest share of traffic. The z-test confirms the observed differences are **not statistically significant**, meaning there is no reliable evidence the new page improves conversions.

**Recommendation:** Retain the existing (old) page. If the team believes the new design has potential, consider extending the experiment or testing a further-redesigned variant before any rollout.

<br>

## Future Improvements

- [ ] Segment analysis by device type (mobile vs. desktop) to uncover hidden conversion patterns
- [ ] Extend experiment duration to gather more data and reduce variance
- [ ] Apply logistic regression to model conversion probability using multiple features (country, time, page)
- [ ] Build an interactive Power BI or Tableau dashboard for real-time monitoring

<br>

## Author & Contact

**Sakib Ahmed**

- GitHub: [@sakib007q](https://github.com/sakib007q)
- LinkedIn: [linkedin.com/in/sakibahmed007q](https://www.linkedin.com/in/sakibahmed007q/)

---

*⭐ If you found this project useful, feel free to star the repository!*
