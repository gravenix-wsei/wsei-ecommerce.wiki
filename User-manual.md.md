# User Manual

This manual provides step-by-step instructions for using the WSEI E-commerce administration panel.

## Accessing the Administration Panel

Navigate to the application at `http://localhost:8080/`. You will be automatically redirected to the login page, or you can access it directly at `http://localhost:8080/admin`.

<img width="1487" height="780" alt="login" src="https://github.com/user-attachments/assets/5588b5ed-4129-4f93-99fe-b71a1bde695b" />

**Default Credentials:**
- Username: `admin`
- Password: `password`

After logging in, you will access the admin panel with super administrator privileges.

## Dashboard Overview

<img width="1486" height="777" alt="dashboard" src="https://github.com/user-attachments/assets/8cd9cacc-5654-424f-ac86-6d0131a75803" />

The dashboard provides quick access to all management sections through the sidebar navigation on the left side of the screen.
### Accessing API Documentation

The administration panel provides direct access to the interactive API documentation. Click on the **"View Ecommerce API V1 Docs"** link in the top-right corner of the screen to access the Swagger/OpenAPI specification interface.

<img width="1478" height="785" alt="swagger" src="https://github.com/user-attachments/assets/23fc7a29-39ed-484a-8547-ecad8f9b59e6" />

This interactive documentation allows you to:
- Browse all available API endpoints
- View request/response schemas
- Test API calls directly from the browser
- Understand authentication requirements

## Managing Products

Most entity management pages in the application follow a similar structure. This section uses the Products page as an example.

### Viewing Products

Click on the **Products** tab in the sidebar to view all products.

<img width="1490" height="780" alt="products" src="https://github.com/user-attachments/assets/17259c60-f519-4c36-a05f-3290fbbc6a5d" />

Each product row displays action icons that allow you to:
- **View** product details
- **Edit** product information
- **Delete** the product

### Adding a New Product

1. Click the **Add product** button in the top-right corner
2. Fill in the product form with required information

<img width="1491" height="783" alt="add_product" src="https://github.com/user-attachments/assets/566d6d1b-0b9e-4409-bdf3-06787cb2755a" />

3. Click **Save** to create the product
4. You will be redirected to the products list where the new product is now displayed

**Note:** Other entity management pages (Categories, Customers, Orders) follow the same workflow.

## Settings

### Managing Administrators

The Settings section allows you to create additional administrator accounts and configure their permissions.

<img width="1481" height="777" alt="settings" src="https://github.com/user-attachments/assets/10e7c927-0b1c-4557-b261-7f7105745744" />

1. Navigate to **Settings** in the sidebar
2. Select **Admin Users** to view the list of all administrators
3. Click **Add** to create a new administrator account

### Configuring User Permissions

When creating or editing an administrator, you can assign specific role-based permissions. For example, to create an administrator who can only view and manage orders:

<img width="1479" height="780" alt="settings-orders" src="https://github.com/user-attachments/assets/073d84e7-108d-4bc6-93a1-0a433e845bcc" />

1. Select only the **Order Manager** role
2. Scroll down and click **Save**

### Permission-Based Access

When the new administrator logs in, they will only see the sections they have permission to access:

<img width="1484" height="778" alt="orders-dashboard" src="https://github.com/user-attachments/assets/5cd27101-f1e2-4b3a-9432-9c37b9e724de" />
<img width="1479" height="778" alt="orders-dashboard2" src="https://github.com/user-attachments/assets/1eeab9cd-7c06-48eb-a1a2-5b96acbbee75" />

In this example, the administrator can only access the Orders section based on their assigned permissions.