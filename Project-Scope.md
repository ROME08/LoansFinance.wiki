# Purpose
This web application will manage the loans of the car seller bluff autos.

# Deliverables
* Login Page that works with authentication
* Enable managing loans and building new loans
* Generation of amortization schedule for loans
* Administrate users
* Define role-based access control to restrict certain features to specific user roles. 

# Constraints:
* To reduce complexity we will reduce authentication and authorization to ASP.NET Core Identity
* The data store for authentication is in place of the principal database of the application

Features: Establish Authorization Schema for three roles:

Seller: Create, Edit, View their loans
Buyer: View their loans
Admin: Oversee all loans
Main Entity/Subject: Loans