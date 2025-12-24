# Nothing


Task Assignment For Checkout with Stripe In Nodejs:

Implement Simple Checkout with Stripe in MERN Stack Framework

Your task is to create a basic web page that allows users to browse products, add therm to a cart, and make a simple checkout payment using Stripe's API:

https://docs.stripe.com/api

Application Features

1. Design a simple and intuitive web page that resembles an e-commerce platform.

2. You can use mock data to display the product data.

3. Display a list of products, each with an "Add to Cart" button.

4. Implement a cart icon that shows the number of items added to the cart

5. Allow users to click the cart icon to view their selected items and proceed to the checkout page.

6. On the checkout page, include an email input field and fields for payment details.

7. Make it mandatory for users to provide their email address before proceeding with the payment.

8. Upon clicking "Proceed to Checkout," redirect the user to the Stripe payment checkout page.

9. After completing the Stripe checkout process, redirect users to a page indicating the payment status (success or failure).

10. After a successful payment, display a confirmation message or a "Thank You" screen.

11. After a failed payment, display a "Payment Failed" message on the screen.

Backend Requirements

12. Maintain an orders database table to track all transactions.

13. On successful payment, save order details in the database, including purchased Items, payment status, transaction ID (from the Stripe Payment Intent ID), and customer email address

14. On payment failure, save order details in the database, including purchased. items, payment status, transaction ID (from the Stripe Payment Intent ID), and customer email address.

15. Update order status using the Stripe webhook

Code Quality and Standards

16. Focus solely on meeting the specified requirements in this document.

17. Follow consistent coding standards and conventions.

18. Modularize the code into reusable components or functions.

19. Document the code thoroughly vor readability and maintainability.

20. Structure the source code properly, with clear separation of concerns and adequate documentation.

Documentation and Deliverables

21. Include a brief README file explaining how to run the application and any additional setup required.

22. Create a video demonstrating the codebase and the application's functionality. with voice narration.

23. Provide additional data files, such as env, if used in the application.

24. Upload the complete source code to a single GitHub repository, categorizing the backend and frontend components appropriately.

25. The app should be working properly when downloaded and run.
