Consider the example system given in figure 1.
The system models a retailer that sells products to customers via a website.
It consists of 3 services:
+ **Stock**: Knows which products are on stock. A product can only be purchased if it is on stock.
+ **CRM**: Contains information about the customers and is responsible for all interaction with the customers
+ **Accounting**: Is responsible for producing billing information when a product is sold

![Figure 1. Diagram of the example system](https://github.com/jweibel22/EasyNetQ.Blocker/blob/master/Resources/EasyNetQTests.PNG)

Figure 1. Diagram of the example system

The specification of the messages are as follows:

    public class ProductReceivedFromSupplier
    {
        public int ProductId { get; set; }

        public int NumberOfItems { get; set; }
    }

    public class PurchaseProduct
    {
        public int ProductId { get; set; }

        public int CustomerId { get; set; }
    }

    public class ProductPurchased
    {
        public int ProductId { get; set; }

        public int CustomerId { get; set; }
    }

    public class CustomerBilled
    {
        public int ProductId { get; set; }

        public int CustomerId { get; set; }

        public decimal Price { get; set; }
    }

    public class ReceiptWasSent
    {
        public int ProductId { get; set; }

        public int CustomerId { get; set; }
    }

A simple first test could look like this:

        [Test(Description = "Check that customer gets billed when a product is purchased")]
        public void Test1()
        {
            executor
                .Do(() => messagePublisher.Publish( new PurchaseProduct
                {
                    ProductId = productId,
                    CustomerId = customerId
                }))
                .Return()
                .When(MessageMatcher<CustomerBilled>.Any(),
                      MessageMatcher<ReceiptWasSent>.Any().WaitFor(TimeSpan.FromSeconds(5)));

        }
