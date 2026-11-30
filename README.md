# Carteen

## 1. Project Title

**Carteen: A Java-Based Canteen Cart and Order History System**

## 2. Project Description

Carteen is a Java-based canteen cart and order history system. It allows students to select a canteen shop, browse its products, add items to a cart, place an order, and review previous orders. The system provides a Swing graphical user interface (GUI) and a console interface, both built on the same model and service classes.

### UML Class Diagram

![UML Class Diagram](docs/UMLDiagram.png)

## 3. Problem Being Addressed

Waiting in line at the canteen consumes break time, and students often do not know the total cost of their meal until they reach the counter. Students also have no convenient way to review their previous orders. Carteen allows students to prepare an order in advance, view the running total, and consult their order history.

## 4. Project Objectives

- To apply the principles of Object-Oriented Programming in a working system.
- To provide a cart that displays item subtotals and the total price.
- To allow students to browse shops and products and place an order through a checkout process.
- To record previous orders with their date, items, and total.
- To validate user input and display clear error messages.
- To organize the code into separate model, service, and user interface layers.

## 5. Target Users

- Students who wish to plan and compute the cost of their canteen orders in advance.

## 6. Main Features

- Browsing of the available canteen shops
- Viewing of each shop's products and prices
- Adding products to the cart with a chosen quantity
- Cart display with item subtotals and total price
- Increasing, decreasing, and removing cart items
- Checkout with a confirmation prompt
- Order history showing the order number, date, items, and total
- Input validation with clear messages
- Graphical and console interfaces

## 7. Technologies Used

- Java (JDK 11 or higher)
- Java Swing and AWT (graphical user interface)
- Java Collections and `java.time.LocalDateTime`
- Git and GitHub (version control)

## 8. Team Members and Roles

| Name | Role |
|---|---|
| Abarico, Ivy Keith R. | Technical Writer |
| Labog, Rodward Lucio F. | Front-End Developer |
| Maldonado, Sergie Alexis S. | Back-End Developer |

## 9. OOP Concepts Demonstrated

- **Encapsulation:** Model classes (`Product`, `CartItem`, `Order`, `OrderItem`) use private fields accessed through getters, and their constructors validate arguments. Service classes return copies of their internal lists.
- **Abstraction:** Service classes (`CartService`, `CheckoutService`, `HistoryService`, `MenuService`) hide the business logic from the user interface.
- **Inheritance:** GUI classes extend Swing classes, such as `MainMenu_GUI` extending `JFrame` and the panel classes extending `JPanel`.
- **Polymorphism:** Button actions are supplied through interfaces and lambda expressions (`ActionListener`, `Runnable`), so each component performs a different action through the same type.
- **Enumerations:** `Shop` and `FoodCategory` define fixed sets of values.
- **Exception Handling:** `IllegalArgumentException` is thrown for invalid data, and `InputMismatchException` is handled in the console menu.

## 10. Instructions for Running the Program

**Requirement:** Java Development Kit (JDK) 11 or higher.

1. Clone the repository and open a terminal in the project's root folder. The program must be run from this folder because the images are loaded using relative paths.

   ```bash
   git clone https://github.com/Saerji/Carteen.git
   cd Carteen
   ```

2. Compile the source files.

   Linux / macOS:
   ```bash
   javac -d bin $(find src -name "*.java")
   ```

   Windows (PowerShell):
   ```powershell
   javac -d bin (Get-ChildItem -Recurse src -Filter *.java).FullName
   ```

3. Run the program.

   Graphical interface:
   ```bash
   java -cp bin ui.gui.MainMenu_GUI
   ```

   Console interface:
   ```bash
   java -cp bin Main
   ```

## 11. Sample Screenshots

| Menu Page | Menu Page (Continued) |
|---|---|
| ![Menu Page](screenshots/menu-page.png) | ![Menu Page (Continued)](screenshots/menu-page2.png) |

| Product List 1 | Product List 2 | Product List 3 |
|---|---|---|
| ![Product List 1](screenshots/product-list-1.png) | ![Product List 2](screenshots/product-list-2.png) | ![Product List 3](screenshots/product-list-3.png) |

| Product List 4 | Product List 5 | Product List 6 |
|---|---|---|
| ![Product List 4](screenshots/product-list-4.png) | ![Product List 5](screenshots/product-list-5.png) | ![Product List 6](screenshots/product-list-6.png) |

| Product List 7 | Product List 8 | Product List 9 |
|---|---|---|
| ![Product List 7](screenshots/product-list-7.png) | ![Product List 8](screenshots/product-list-8.png) | ![Product List 9](screenshots/product-list-9.png) |

| Product List 10 | Product List 11 |  |
|---|---|---|
| ![Product List 10](screenshots/product-list-10.png) | ![Product List 11](screenshots/product-list-11.png) |  |

| Cart | Empty Cart | Checkout Confirmation |
|---|---|---|
| ![Cart](screenshots/cart.png) | ![Empty Cart](screenshots/empty-cart.png) | ![Checkout Confirmation](screenshots/confirm-checkout.png) |

| Order Successful | Order History | Sign Out |
|---|---|---|
| ![Order Successful](screenshots/order-success.png) | ![Order History](screenshots/order-history.png) | ![Sign Out](screenshots/sign-out.png) |

## 12. Known Limitations

- Orders and history are stored in memory only and are lost when the program is closed.
- There is no login system; the Sign Out button does not switch accounts.
- Order numbers restart at 1 each time the program runs.
- Products and prices are fixed in the source code.
- Some shops do not have images.

## 13. Future Improvements

- Login system with a separate order history for each account
- Budget tracker based on the cart total
- Saving of orders to a file or database
- Loading of menu data from a file or database

## 14. Project Contributors

| Name | GitHub |
|---|---|
| Abarico, Ivy Keith R. | [@ivyprofen100mg](https://github.com/ivyprofen100mg) |
| Labog, Rodward Lucio F. | [@IamRodward](https://github.com/IamRodward) |
| Maldonado, Sergie Alexis S. | [@Saerji](https://github.com/Saerji) |

The team thanks Mr. Juriel U. Comia for his guidance throughout the course.
