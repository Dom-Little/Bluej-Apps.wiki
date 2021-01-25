
## Description
The applications is used to keep track of the quantity of a set of products that are bought and sold.  
Each product must contain a name, and id and the quantity currently in stock.
## Requirements
The application must simulate the following features
1. **Add** any number of new products to a stock list
2. Accept **delivery** various quantities of existing products
3. **Sell** quantities of products from stock
4. **Rename** a product from the stock list based on ID
5. **Remove** a product from the stock list based on ID
6. **Print** a list of all products and their stock levels   
7. **Print** a list of products based on part of the product name
8. **Print** a list of products whose stock levels are low

The program must use an **ArrayList<Product>** so that there is no limit to how many products can be added to stock.
There must also be a class (StockDemo) whose sole purpose is to demonstrate that the application can meet these requirements.  
For testing purposes at add 10 products, deliver 10 products and sell least 10 products in the stock list.  Make sure that errors messages will be displayed if a user tries to sell more of a product than is in stock or if they try to find a product that does not exists.
## Testing
You must create a StockManager object that can be called stock, or manager.  Then create a StockDemo object called demo and pass it the stock object as shown below
### Passing stock to the demo object
![Passing stock to the demo](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/StockDemo.jpg)
### Printing all the stock
![Printing All Projects](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/StockDemoTests.jpg)
## Design
![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App04-classes.jpg)

## Testing
[Testing Product](https://github.com/Dom-Little/Bluej-Apps/tree/master/app04-products//Products.txt)
   

## Evaluation
1. The user can add any number of stock to the stock list.
2. They can sell items from the stock list.
3. They can remove and rename items on the list.
4. They can print stock based on its name, it can print all stock that is below a certain threshold and it can print all stock and its product ID.