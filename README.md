# Shopflow_340_Brian

1. The purpose of this project is to take multiple messy spreadsheets, take the data, standardize it, and turn it into a database that we can access through the web. The website must be static, and allow a normal, not signed in user to view but not change any of the data. All of the data provided is realistic, and stays realistic, while being fictional.

2. Upon entering a product name into the website, the javascript sends an http request containing the searched term to the proper netlify function. Then netlify validates the request method and the search parameters before allowing the website to retrieve server side environment variables and connecting by using the shopflow_reader account, while using tls encription and certificate validation. Next, the netlify function sends the SQL query to MySQL, which executes the query and returns the requested records back to the function. The netlify function then converts the query results into a JSON using JSON.stringify(), and returns them through a HTTP response. After this, the front end javascript processes the JSON data and updates the webpage to display the results from the HTTP response.

3. The customers table has the primary key customer_id, and the table holds the information about each customer.
   The products table has the primary key product_id, and the table holds the product catalog and the inventory for the products.
   The orders table has the primary key order_id, and the table holds the customers order information.
   The order_items table has the primary key order_item_id, and the table holds the individual products within the orders.
   The reviews table has the primary key review_id, and the table holds the customer product reviews and their information.
   The abandoned_carts table has the primary key cart_id, and the table holds the shopping cart activity.
   The support_tickets table has the primary key ticket_id, and the table holds the information for customer support requests.
 
   The table and key relationships are:
   Parent table:  Child table:     Foreign key:
   customers      orders           customer_id
   orders         order_items      order_id
   products       order_items      product_id
   products       reviews          product_id
   customers      reviews          customer_id
   customers      abandoned_carts  customer_id
   customers      support_tickets  customer_id
   orders         support_tickets  order_id

   mapping:
   Old file name:                  New table name:
   customer_support_tickets.csv    support_tickets
   abandoned_carts.csv             abandoned_carts
   product_reviews.csv             reviews
   order_items_detail.csv          order_items
   orders_history.csv              orders
   products_catalog.csv            products
   customers_data.csv              customers

4. The most important data to clean was the date formats, incomplete phone numbers, supplier ID formats, and the NULL values. It was crucial to ensure that the dates were uniform, as if they weren't, it would raise inconsistency within the database and cause errors to pop up. The phone numbers all needed to be complete as well, and if they weren't complete, they needed to be changed to null. If there were phone numbers of varrying lengths, and or incomplete, then there could be errors when searching for certain individuals within the database. We needed to make sure that a NULL value was actually a NULL value, so any items that were blank in the records were changed to the SQL definition of a NULL value. Supplier IDs needed to be uniform, as it significantly reduces complexity within the database and makes it easier to look for a specific supplier.
It was important to ensure that data integrity was not compromised during the import process. For this we made sure that all parent tables were properly loaded before any of the child tables. Alongside this, we made sure that foreign-key checks were enabled, and used database constraints to ensure that relationships were valid. Besides this, we also used a safeguard to make sure that there weren't any accidental duplicate imports.
After all checks, we got the results of:
144 succesfully imported records
7 populated tables
8 foreign key relationships
0 orphan records
40 preserved NULL values
7 InnoDB tables
and assurance that foreign key checks are enabled.

5. The website queries use a few different kinds of queries to select the different kinds of data. For product retrieval, SQL uses SELECT and WHERE. For product searches, it uses LIKE. for customer lookup and the search, it uses parameterized queries. Finally, for analytics reports it uses a combination of JOIN, GROUP BY, SUM, and COUNT. For the delivered revenue reports, we can filter the orders by Delivered to find only the items we are looking for. For product discounts, we can use line_total, for some of the queries we need to make sure there arent any duplicate order or customer counts when we join the tables, and for that we can use count(distinct). when there is a NULL that we need to display as '0', then we can use COALESCE().
After successfully verifying that the website and the notebook had the same results, these were my results:
Active product count: 18
Total order count: 20
With the web results matching the notebook for the analytics revenue comparisons and customer information comparisons.

6. The main reason why we use shopflow_reader as the account for the website is to make the potential damage from the website being compromised as small as possible. If we used avnadmin, the attacker would have full access to the database and any changes they wanted to make, whereas with shopflow_reader, they would only have the minimum permissions to read the tables. that is the principal of least privilege, we do not want the account to have any more privilege than absolutely necessary for it to do its job. We need avnadmin to properly set up the database as there are many differnt setting we nmeed to change, such as setting up TLS encryption and ensuring that the permissions are set for the other user. we made sure that shopflow_reader had no permissions to do anything at first, then we added only the permissions to read the specific tables that it needed for the website to run properly.

7. for setting up this same project you would need the following confiuration for your enviornment variables:
DB_HOST=<aiven-host>
DB_PORT=<aiven-port>
DB_USER=shopflow_reader
DB_PASSWORD=<password>
DB_NAME=shopflow
DB_CA_CERT=<aiven-ca-certificate>
Make sure you have an aiven account set up.
Then you would need to clone the repository to your own github.
Install the project dependencies, which can be done using npm ci.
Next you need to connect your github to netlify, and configure the enviornment variables.
next you should verify that your netlify functions are accessable.

There are a number of tests that should be ran to ensure that everything is working as it should, some of which are:
Test:                                    Expected Result:
Browsing Products                        18 Active Products
Nonexistent Product Search               No Results
Matching Email                           Matching customer
Nonexistent Email                        Validation Error
Invalid Analytics Request                HTTP 400 Response
SQL Injection Attempt                    Rejected Input or Input Treated as Data
Unauthorized database Update or Delete   Permission Denied
