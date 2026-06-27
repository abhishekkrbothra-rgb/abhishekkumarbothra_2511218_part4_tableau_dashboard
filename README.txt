Executive Sales & Profitability Dashboard (Tableau)

Business Problem Summary
The retail leadership team requires an executive-level interactive dashboard to monitor ongoing sales performance, channel margins, regional variances, categorical bottlenecks, delivery delays, and product returns. Rather than displaying siloed transactional metrics, this analytical suite tells an integrated business story, identifying hidden margin drags (e.g., discount-driven erosion, shipping lag) and locating operational pockets ready for capital investment.

---

Task 1: Data Connection & Structural Schema Verification

The dataset 'data/dashboard_sales_data.xlsx' was loaded into Tableau and inspected across all field types. The structural taxonomy is mapped below to ensure flawless data roles and aggregation settings.

Fields & Tableau Data Type Mapping

 Attribute Category 	 Field Technical Name 	 Tableau Data Type 	 Data Role 	 Strategic Business Purpose 
 Temporal Keys	order_date','ship_date'	 Date 	 Dimension 	 Establishes timelines for temporal trend analysis and tracking delivery lag. 
 Geographic Keys	regio','state','city' 	 String 	 Dimension (Geographic Role) 	 Maps spatial performance and isolates geographic profit pockets. 
 Categorical Identifiers	order_id','customer_id'	 String 	 Dimension 	 Controls transactional distinct counts and calculates average values. 
 Categorical Labels	customer_segment','category','sub_category','product_name','ship_mode','campaign_channel'	 String 	 Dimension 	 Breaks down performance analysis across lines, shipping choices, and acquisition channels. 
 Numerical Measures	sales','profit','quantity','discount','delivery_days','customer_rating' 	 Decimal / Integer 	 Measure (Continuous) 	 Provides quantitative baseline values for revenue, volume, and satisfaction tracking. 
 Binary Indicators	return_flag'	 Integer 	 Measure / Dimension Switch 	 Set as a binary switch (0 = Kept, 1 = Returned) to track reverse logistics. 

---

Strategic Data Assumptions & Baseline Adjustments

During the data connection phase, the following business logic assumptions were documented to guide dashboard design:

1. Transactional Granularity: Every single row in the dataset represents a unique product line item within a customer's order. An individual `order_id` can bridge multiple rows if a customer checks out with different product types simultaneously.
2. The Discounting Format: The `discount` measure is recorded as a clean decimal value (e.g., `0.20` represents a 20% price deduction). For display purposes and custom calculations, this will be formatted to standard percentages.
3. Return Rate Aggregation Mechanics: Because `return_flag` is explicitly populated as `1` for a returned item and `0` for an accepted item, calculating the corporate return rate in Tableau must be done using a custom field (`SUM([return_flag]) / COUNT([order_id])`), rather than simply averaging the raw column.
4. Spatial Role Mapping: The fields `state` and `city` are verified as containing Indian locations (e.g., Punjab, Rajasthan, Goa). The geographic roles in Tableau are explicitly mapped to country-level matching to ensure maps render without errors.
5. Differentiating Operational Metrics: `delivery_days` is a pre-calculated measure capturing the exact duration between the order being placed and final shipment. We will use this field to build our operational delivery delay buckets.

