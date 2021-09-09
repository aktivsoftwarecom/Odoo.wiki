Manufacturing, unlike other industries, faces a lot of employee/workforce-related issues.

As a consequence, the manufacturing process is adversely affected. Here’s one of the common scenarios you as a manufacturer might be facing.

A furniture manufacturing company using [Odoo 14](https://www.aktivsoftware.com/odoo-14-because-your-business-deserves-a-clever-software/) for Bill of Materials and other MRP tasks has received multiple chair production orders. Now, upon vendor’s confirmation, the manufacturer will create a manufacturing order in its system.

Suppose the manufacturing order for the chair includes five seats and ten arm brackets.

Once the MO is created in Odoo, the assigned worker will pick the required BoM components from the warehouse.

The worker is ready to pick the order from the warehouse. The manufacturer noticed that two of the arm brackets available on-hand are defective or, in other cases, misplaced, requiring 12 arm brackets instead of 10.

However, Odoo’s default flow will allow the manufacturer to update the arm brackets quantity to 12, but it will not reflect in the worker’s picking transfers. Thereby, leaving the worker with no updates, the manufacturer will need to assign another worker to pick two more arm brackets and will have to go through the whole process once again.

Be it small or large, picking iterations due to lack of synchronization will result in delayed production and an inefficient supply chain.

We developed a customized Odoo 14 Bill of Materials flow to avoid such problems, wherein the quantity of components is synced between manufacturing orders and transfers.

## **Run-time Updates of Odoo BoM Components during Manufacturing Process**

As per the custom flow, the manufacturer can sync and manage the BoM component quantity with workers parallelly.

* The worker can see the updated quantity of Odoo BoM components in an active transfer when the manufacturer changes a component line’s quantity in MO.

* If the manufacturer adds a BoM component that doesn’t exist in active transfer or MO, a new line will be added and updated for the worker.

* If the manufacturer updates the BoM components or their quantities after the MO is confirmed, a new transfer will be instantly created for the worker apart from the completed one.

**## Demonstration of the Odoo 14 Bill of Materials Custom Flow:**

Create a MO for any product with routes set as manufacturing and confirm MO.
![](https://www.aktivsoftware.com/wp-content/uploads/2021/08/bom1-768x374.png)

When MO is confirmed, a transfer will be created; this transfer will have all components with a quantity greater than 0.
https://www.aktivsoftware.com/wp-content/uploads/2021/08/bom2-768x338.png

When a component’s quantity is changed in MO, the custom Odoo BoM flow will reflect the quantity changes in the active transfer. As you can see in the previous image, the screw quantity was set to 5 and in the below-given image, it is changed to 10.
https://www.aktivsoftware.com/wp-content/uploads/2021/08/bom3-768x374.png

Updated component quantity is reflected in the ready stage.
https://www.aktivsoftware.com/wp-content/uploads/2021/08/bom4-768x338.png

Now the manufacturer adds another BoM component to the existing MO.
https://www.aktivsoftware.com/wp-content/uploads/2021/08/bom5-768x338.png

If no active transfer exists, a new transfer will be created on updating the Odoo BoM component’s quantity with 0 as default.
https://www.aktivsoftware.com/wp-content/uploads/2021/08/bom6-768x338.png

The newly added BoM component and its quantity will be carried forward to a new transfer. You can see in the below screenshot, there are two transfers available for the same MO.
https://www.aktivsoftware.com/wp-content/uploads/2021/08/bom7-768x338.png

https://www.aktivsoftware.com/wp-content/uploads/2021/08/bom8-768x338.png

We know the business as usual isn’t enough at times, and that’s where we require customizations to increase efficiency. [Schedule a live demo](https://www.aktivsoftware.com/contact-us/) of the custom Odoo Bill of Materials functionality with our consultants.

**Note- Check the original version of this article: **

https://www.aktivsoftware.com/odoo-14-bill-of-materials-custom-flow/