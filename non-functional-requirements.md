# Non-Functional Requirements
| ID | Category | Requirement / acceptance target |
|---|---|---|
| NFR-01 | Performance | Common pages should load within 3 seconds under normal expected load. |
| NFR-02 | Security | Passwords must be stored using a strong salted password-hashing method; credentials must use encrypted transport. |
| NFR-03 | Availability | Target service availability is 99.5% per month, excluding planned maintenance. |
| NFR-04 | Usability | A first-time customer should be able to place an order with clear guidance and no specialist training. |
| NFR-05 | Compatibility | The interface should support current major desktop and mobile browsers. |
| NFR-06 | Reliability | The system must not create duplicate orders when a customer retries a checkout request. |
| NFR-07 | Maintainability | Requirements, design, and test artifacts must be version-controlled and traceable. |
| NFR-08 | Scalability | The design should allow additional restaurants and concurrent customers without redesigning core entities. |
| NFR-09 | Privacy | Customer contact and delivery details must be accessible only to authorized roles. |
| NFR-10 | Accessibility | Forms and navigation should support keyboard use and readable labels. |

## Requirement gathering techniques
1. Interviews: discuss customer ordering needs and restaurant order-handling processes.
2. Questionnaires: collect preferences from a wider group of potential customers.
3. Observation: review how staff currently receive and process orders.
4. Document analysis: inspect sample menus, order slips, and payment receipts.

## Validation
Requirements are reviewed by the product owner and representative customer/restaurant stakeholders. Each requirement should be clear, testable, feasible, and traceable to at least one test case.
