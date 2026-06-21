chinook scripts

-- all customers who live in Brazil, ordered alphabetically by their first name.

SELECT FirstName, LastName, Country
FROM Customer
WHERE Country = 'Brazil'
ORDER BY FirstName;


Insight: This query isolates our exact user footprint within the Brazilian market, providing the marketing team with a clean, alphabetized contact list for localized email campaigns and regional promotions.



-- every customer alongside the name of the employee who acts as their Support Representative.

SELECT 
    c.FirstName AS CustomerFirst, 
    c.LastName AS CustomerLast, 
    e.FirstName AS SupportRepFirst, 
    e.LastName AS SupportRepLast
FROM Customer c
INNER JOIN Employee e 
    ON c.SupportRepId = e.EmployeeId;
    
    
    Insight: By bridging the Customer and Employee tables, we generated a complete directory that links every active client to their dedicated internal representative. This ensures no accounts are "orphaned" and provides visibility into support workloads.
    
    

-- breakdown of total sales revenue by year and month.

SELECT 
    YEAR(InvoiceDate) AS SalesYear, 
    MONTH(InvoiceDate) AS SalesMonth, 
    SUM(Total) AS MonthlyRevenue
FROM Invoice
GROUP BY 
    YEAR(InvoiceDate), 
    MONTH(InvoiceDate)
ORDER BY 
    SalesYear ASC, 
    SalesMonth ASC;
    
    
    Insight: This timeline breaks down total transaction value by year and month. It allows leadership to identify seasonal purchasing peaks, track long-term growth trajectories, and forecast upcoming financial quarters.
    
    
    -- comprehensive table of tracks that includes the album title and the artist's name
    
    CREATE VIEW vw_ComprehensiveTrackList AS
SELECT 
    t.TrackId,
    t.Name AS TrackName,
    a.Title AS AlbumTitle,
    art.Name AS ArtistName,
    t.UnitPrice
FROM Track t
INNER JOIN Album a 
    ON t.AlbumId = a.AlbumId
INNER JOIN Artist art 
    ON a.ArtistId = art.ArtistId;
    
    
    Insight: We built a permanent, flattened reporting layer that automatically combines tracks, albums, and artists. This infrastructure acts as a live dashboard, eliminating the need for complex manual reporting and speeding up downstream data pipelines.
    
    
    
    
        sales sample data scripts
        
        -- customers we have in each country, sorted from highest to lowest

SELECT Country, COUNT(CustomerId) AS TotalCustomers
FROM Customer
GROUP BY Country
ORDER BY TotalCustomers DESC;



Insight: This ranks our operational regions by total customer volume. By identifying where our heaviest concentrations of users live, we can make data-driven decisions on where to allocate international marketing budgets next.


-- product lines that have generated over $500,000 in total sales, along with their average deal size.

SELECT 
    PRODUCTLINE, 
    SUM(SALES) AS TotalRevenue,
    AVG(SALES) AS AverageDealSize
FROM sales_data_sample
GROUP BY PRODUCTLINE
HAVING SUM(SALES) > 500000
ORDER BY TotalRevenue DESC;


Insight: We isolated our most lucrative business segments—the product lines generating over half a million dollars in total revenue. By also pulling the average deal size for these segments, the sales team knows exactly what target value to aim for when pitching these premium products.




-- list of specific order numbers and their sales amounts, but only for orders that were strictly higher than our overall average order value.

SELECT 
    ORDERNUMBER, 
    SALES 
FROM sales_data_sample
WHERE SALES > (
    SELECT AVG(SALES) 
    FROM sales_data_sample
)
ORDER BY SALES DESC;



Insight: This dynamically filters out baseline, everyday transactions to focus strictly on deals that mathematically exceed our overall historical average. This is critical for the finance team when auditing high-impact sales or calculating regional performance bonuses.




-- rank individual orders from highest to lowest sales value, but that ranking should restart for each distinct Product Line

SELECT 
    ORDERNUMBER, 
    PRODUCTLINE, 
    SALES,
    RANK() OVER (PARTITION BY PRODUCTLINE ORDER BY SALES DESC) AS SalesRank
FROM sales_data_sample;


Insight: Instead of just looking at the biggest sales overall, this logic ranks the top orders within each specific product category. This allows us to see the best-in-class deals for cheaper product lines without them getting overshadowed by inherently expensive categories (like comparing best motorcycle sales vs. best classic car sales).




-- top 10 customers based on their Lifetime Value

SELECT 
    CUSTOMERNAME, 
    COUNT(DISTINCT ORDERNUMBER) AS TotalOrders, 
    SUM(SALES) AS LifetimeValue
FROM sales_data_sample
GROUP BY CUSTOMERNAME
ORDER BY LifetimeValue DESC
LIMIT 10;



Insight: This identifies our "Whales"—the top 10 accounts ranked by absolute lifetime value. By also counting their distinct orders, we can segment these VIPs into two groups: those who buy frequently vs. those who make rare but massive bulk purchases.
        
        
        
    -- average order value, but only for customers who have spent over $100,000 in total lifetime value.
    
    WITH HighValueCustomers AS (
    -- Step 1: Identify the big spenders
    SELECT CUSTOMERNAME, SUM(SALES) AS LifetimeSpend
    FROM sales_data_sample
    GROUP BY CUSTOMERNAME
    HAVING SUM(SALES) > 100000
)
-- Step 2: Query against that temporary table
SELECT 
    s.CUSTOMERNAME, 
    AVG(s.SALES) AS AverageOrderValue
FROM sales_data_sample s
INNER JOIN HighValueCustomers hvc 
    ON s.CUSTOMERNAME = hvc.CUSTOMERNAME
GROUP BY s.CUSTOMERNAME
ORDER BY AverageOrderValue DESC;



Insight: By focusing exclusively on clients who have spent over $100,000, we calculated the Average Order Value (AOV) specific to our top tier. This provides a baseline metric; to maintain our highest revenue streams, account managers must ensure their VIP clients consistently hit or exceed this specific order size.
    
    
    
    
    
    
