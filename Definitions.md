The Admin API provides access to the backend services. It is a RESTful API and 
uses resource-oriented URLs. The API accepts JSON-encoded request bodies and 
returns JSON-encoded responses. 
We provide some background information on how the API works and how to use it 
effectively. 
Admin API core concepts 
Concept 
Companies 
Master category 
Merchant 
category 
Product variant 
Product 
Definition 
Companies are separate legal entities operating within their own tenant-specific instance. 
Master categories define the tree structure of the products (assortment) such as "Ladies > Clothes > Dresses". They are not visible in the frontend. 
Merchant categories are existing assortment categories that need to be assigned to available master categories. 
A product variant is a unique instance of a product distinguished by its size. Prices and taxes are linked to a product variant. 
A product is a collection of one or more 
variants with some shared attributes 
Shop 
Shops and assortments can be entirely customized, but can also share specific information to facilitate multi-shop management. 
Shop categories 
Shop Categories structure the assortment in the frontend. 
