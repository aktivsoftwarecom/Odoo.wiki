Odoo’s standard flow allows customers to make batch payments directly from the Customer Invoices list view. All you need to do is select multiple invoices of a single customer and register payment as the next step, and you are done.

The only limitation here is, the customer will not be able to select the invoice payment method in Odoo.

Suppose one of your customers wants to make a batch payment for a single/multiple invoices for which the total invoice amount is $10000. The customer wants to make an “Open” payment of $5000 through the bank and another “Open” payment of $5000 through cash.

In such cases, Odoo Batch Payment would not provide any option to let the user choose the payment mode or method.

App Recommendation: [Odoo Payment Reminders](https://www.aktivsoftware.com/odoo-payment-reminder-module-for-pending-bills/)

**## How do the customized Odoo Batch Payments work?**

At Aktiv, we have enhanced the [batch payment functionality](https://www.odoo.com/documentation/14.0/applications/finance/accounting/receivables/customer_payments/batch.html) where users can directly go to “multi-payment” and manage multiple payments for a single invoice within a single click along with “Open” and “Write-off” payment options.

**### Configuration:**
![odoo-batch-payments](https://www.aktivsoftware.com/wp-content/uploads/2021/10/image-1024x527.png)

Select invoice and add payment lines for the selected invoice. Accounting >> Customers >> Multiple Payment:

Here, upon selecting customer, the user can see customer-related pending invoices in drop-drown.

Once the user selects the invoice and proceeds with “multi-payment,” it will automatically fetch the whole invoice amount in the first line. Next, it will update the unpaid amount of the selected invoice run-time as the user creates another payment line.

Considering the previous scenario, a payment line of $1000 will automatically appear; if user edits the first payment line and changes the amount to $5000, upon adding another journal line for the remaining amount, the system will automatically update the amount of $5000. Moreover, users can choose the invoice payment method in Odoo Batch Payments as well.

![Odoo-batch-payments](https://www.aktivsoftware.com/wp-content/uploads/2021/10/image-1-1024x472.png)

This “Multi-payment” option also provides a multi-currency facility for open or fully paid invoice payment methods. Users can also see a Smart button of Odoo Batch Payments.

![odoo-batch-payments](https://www.aktivsoftware.com/wp-content/uploads/2021/10/image-2-1024x485.png)

Upon clicking the smart payment button, the user will be redirected to the invoice details. They can view a number of payments, invoice amount, payment modes, and due amount for selected invoices.

![odoo-batch-payments](https://www.aktivsoftware.com/wp-content/uploads/2021/10/image-3-1024x496.png)

**## Reconciliation Enabled for Multiple Invoice Payment Method in Odoo**

If the user chooses the “Write-off” option for “Multi-payment,” the custom flow will also generate write-off entries as per the default Odoo flow. It will also provide a drop-down to help users select the write-off account wherein the difference will be adjusted of the remaining invoice amount.

![odoo-batch-payments](https://www.aktivsoftware.com/wp-content/uploads/2021/10/image-4-1024x474.png)

In the payment Invoice as we have selected the fully-paid option:

![odoo-batch-payments](https://www.aktivsoftware.com/wp-content/uploads/2021/10/image-5-1024x493.png)

Write-Off entry in last payment line:

![odoo-batch-payments](https://www.aktivsoftware.com/wp-content/uploads/2021/10/image-6-1024x495.png)

Contact our [Odoo accounting experts](https://www.aktivsoftware.com/contact-us/) for more information on how the custom Odoo Batch Payments works or schedule a live demo with them

Check the original version here: https://www.aktivsoftware.com/custom-odoo-batch-payments-with-open-and-write-off-option-for-customer-invoice/        