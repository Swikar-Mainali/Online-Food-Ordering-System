# Functional Requirements
## 1. Purpose
The Online Food Ordering System provides a convenient way for customers to view a restaurant menu and submit food orders online.

## 2. Scope
Included: account registration/login, menu browsing/search, cart management, checkout, payment status, order tracking, order history, restaurant order handling, and administrator menu management.
Excluded: live GPS driver tracking, restaurant accounting, inventory forecasting, and multi-country tax handling.

## 3. Functional requirements
| ID | Requirement |
|---|---|
| FR-01 | The system shall allow a customer to create an account using required details. |
| FR-02 | The system shall authenticate registered customers. |
| FR-03 | The system shall display available food items with name, description, price, and availability. |
| FR-04 | The system shall allow customers to search and filter food items. |
| FR-05 | The system shall allow customers to add, update, and remove items in a cart. |
| FR-06 | The system shall calculate the order subtotal and applicable delivery fee. |
| FR-07 | The system shall allow customers to submit an order with a delivery address. |
| FR-08 | The system shall record payment status and provide a payment confirmation or failure message. |
| FR-09 | The system shall allow restaurant staff to accept or reject incoming orders. |
| FR-10 | The system shall allow customers to view order status and previous orders. |
| FR-11 | The system shall allow administrators to add, edit, disable, and remove menu items. |
| FR-12 | The system shall notify the customer when the order status changes. |

## 4. Assumptions and constraints
- A customer has access to an internet-connected device.
- Payment processing is represented by a third-party payment gateway integration.
- The project is a design and management simulation; no production application is implemented.
