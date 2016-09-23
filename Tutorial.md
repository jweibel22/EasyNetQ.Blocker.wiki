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

The test publishes a PurchaseProduct command and waits for the occurence of a CustomerBilled and a ReceiptWasSent message. If the messages don't show up within 5 seconds the test will fail.

Be aware of when you're doing black box and when you're doing white box testing.
The "object under test" when writing a system test is the system itself, thus all assertions made on data or messages that is not observable from outside of the system is white box testing. E.g. data that is sent to a customer via an FTP folder is observable (because the customer is external to the system) but an internal message passed between two services of the system is not observable. There is nothing wrong with doing white box testing if it is done for the right reason, but it couples the test more tightly to the system and will thus make the test more brittle. On the other hand, white box testing e.g. asserting on the occurence and perhaps also the contents of an internal message will make the test more transparent.
Never assert on data or behaviour that is internal to a service (e.g. asserting that data has been written to a database used by one of the services). This will break the encapsulation of the service and is a complete no-go!

Take note that the first test is essentially a black box test. It sends input into the system and asserts on the output coming from the system.
