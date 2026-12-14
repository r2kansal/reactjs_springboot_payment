## Payment Gateway Integration for Stripe, PayPal

This project is a payment gateway integration system that combines 2 payment processors: Stripe and PayPal. The system is built using the Spring Boot framework for the backend and React.js with Redux for the frontend.

### Key Features:

1. Stripe Integration: Integrate Stripe to allow users to make payments using credit cards, debit cards, and other supported payment methods. The system ensures data security through secure tokenization of sensitive payment information.
2. PayPal Integration: Provide users with the option to make payments using their PayPal accounts. The system securely handles the entire PayPal payment process, including authentication and transaction management.
3. User-Friendly Interface: The frontend, developed using React.js and Redux, offers a responsive and intuitive user interface. Real-time updates and feedback on the payment status provide a seamless payment experience.
4. Transaction Management: Efficiently manage transactions, including order processing, payment verification, and error handling. The system ensures reliability and integrity throughout the payment process.
5. Customization and Scalability: The architecture of the project is designed to be easily scalable and customizable. It allows for the future addition of new payment processors, providing flexibility for further expansion.


### API Reference

#### Products Controller Requests

##### Create product 
```
  POST /product
```
| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `name`    | `string` | **Required**. Product name |
| `price`   | `float`  | **Required**. Product price |
| `brand`   | `string`  | **Required**. Product brand |
| `category`   | `string`  | **Required**. Category of product |

##### Get all products

```
  GET /products
```

#### Invoice Controller Request

##### Get all invoices
```
  GET /invoices
```

#### CoinPayments Controller Requests

##### Create payment
```
  POST /dc/create/payment
```
| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `productId`    | `string` | **Required**. Product id |
| `email`   | `string`  | **Required**. Buyer email |
| `currency` | `string`  | **Required**. Currency Transaction (by default $)|

##### Create payment
```
  POST /{method}/create/payment
```
| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `method`    | `string` | **Required**. `paypal` or `stripe` |
| `productId`   | `string`  | **Required**. Product id |

### Tech Stack

**Client:** React, Redux, TailwindCSS, SCSS

**Server:** Spring Boot, PostgreSQL, RestClient, Hibernate-JPA

### Frontend UI photos
![front_end_example](./docs/payment.png)
![front_end_example](./docs/invoices.png)
![front_end_example](./docs/products.png)