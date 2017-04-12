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

Based on the considerations from the previous sections the test framework was designed in such a way that the following basic qualities of a test is facilitated
1. Simplicity (expressive)
2. Transparency
3. Flexibility

1. As mentioned earlier maintainability is one the primary concerns when writing these system tests. For this reason it is imperative that the framework facilitates the writing of simple  tests that are easy to read and understand. They must be both very expressive and very short.
2. When tests fail it must be relatively easy to find the cause of the error.
3. Some workflows and systems require very detailed checks and assertions while others do not.


Now consider again the previous test example. The test consists of a single three part "fluent" statement. 
The "Do" part takes an action to be executed against the system. This could be any type of action, placing a file in an FTP folder, calling a web service or as in the example publishing a message onto the message bus.

The "Return" part takes an optional action that specifies what to return. This is for convenience. If the result of the operation is needed later in the test it can be returned by the executor and stored in a local variable. In the example no action is supplied to the Return() method, and thus the statement returns void.

The "When" part specifies when to return. Writing tests for an EDA is a big challenge because tests are sequential in nature (first do this, assert on this and then do that and so on...) where as the system under test is asynchronous. The test framework must provide some mechanism that makes it possible to specify when an operation has finished. This happens in the "when" part. A set of message matchers can be specified and the executing statement will block until all messages specified in the matchers have been observed or until all timouts (specified using the WaitFor) have occurred. 

A system test written using this test framework is basically a sequence of Do-Return-When operations.

Executing the above test will print the following to the console

     Message matched: ReceiptWasSent
     Message matched: CustomerBilled

This adds to the transparency of the test, aiding the developer in debugging a failing test.
It is possible to get more detailed console logging by setting LogToConsole property:
executor.LogToConsole = true;
With this property set to true, the deserialized json of all messages matched using message matchers will be printed to the console. 

    Test.Messages.ReceiptWasSent
    {
      "ProductId": 1,
      "CustomerId": 1
    }
    Message matched: ReceiptWasSent
    Test.Messages .CustomerBilled
    {
      "ProductId": 1,
      "CustomerId": 1,
      "Price": 10.0
    }
    Message matched: CustomerBilled

Now what if the product is not on stock? The test would start failing due to a timeout because the two messages are never sent.

    Check that customer gets billed when a product is purchased
    Expected message was not received in time:
    DC.Foundation.EasyNetQ.SystemTest.MessageMatching.MessageMatcher`1[Test.Messages.CustomerBilled]

It is not immediately obvious when looking at the failing test result that this timeout occurs due to an error in the Stock service, the Accounting service could just as well have been the cause of the problem. The black-box approach and simplicity of the test comes with a price of less transparency. If the test starts failing it will take some effort diagnosing the problem. If we add a check against the ProductPurchased message to the test it will fail due to the missing ProductPurchased message instead.

        [Test]
        public void NewPricesTest()
        {
            executor
                .Do(() => bus.Publish(new Prices()))
                .Return()
                .When( new IMessageMatcher[]
                {
                    MessageMatcher<Optimization>.Any(msg => msg.PlantId == Constants.PlantId),                   
                    MessageMatcher<ProductionPlan>.Any(msg => msg.PlantId == Constants.PlantId).WaitFor(TimeSpan .FromSeconds(5)),                   
                });
        }
    [insert console output here]

Notice in the above test that only the matcher of the production plan has a timeout. This is because we don't need to be specific about the timeout of the Optimization message, if the production plan is not received within 5 seconds a timeout will occur anyway. If we wanted, we could set a timeout of the Optimization message to say 2 seconds. In that case the test would fail if the Optimization message had not appeared within 2 seconds.
We now know that the Optimizer has failed, it received its input, the Prices message, but never returned the expected output. The test is now more transparent, because a failing Optimizer will now also be detected by the test, but we're now coupled to the Optimization message. If, at a later point in time, it is decided that for some optimization problems the optimizer should send out the AdvancedOptimization message instead, the test will start failing in those situations, even if we have remembered to handle this new message in the Operations service and are sending out ProductionsPlans as expected. This makes our test more brittle. Thus, there is cost-benefit analysis to be made on a test by test basis that should help determine how transparent and how coupled a test case should be. As a general rule, the more unstable the system environment is, the more transparent the test cases needs to be.
Okay, so the optimizer is failing, but why? The obvious next step would be to look in the log files of the service to determine which errors were logged. Logging on to a remote server or accessing some logging aggregator, if you're lucky to have something like that, is time consuming. Let's add a confirmation matcher instead:

        [Test]
        public void NewPricesTest()
        {
            executor
                .Do(() => bus.Publish(new Prices()))
                .Return()
                .When( new IMessageMatcher[]
                {
                    ConfirmationMatcher<Prices>.Any("Optimizer" , "New prices processed"),
                    MessageMatcher<Optimization>.Any(msg => msg.PlantId == Constants.PlantId),                   
                    MessageMatcher<ProductionPlan>.Any(msg => msg.PlantId == Constants.PlantId).WaitFor(TimeSpan .FromSeconds(5)),                   
                });
        }
and look in the console
[insert console output here]
The ConfirmationMatcher is matched when it receives a confirmation message from the consumer with the given name of a message of the given type. If the processing of the message has failed the confirmation message will have it's failed flag set and will contain the stack trace received from the consumer. We don't need to look in the log files, the error can be debugged by looking in the console. Notice again how we have introduced more coupling. We're now depending on the assumption that it is the optimizer service that receives the Prices message. (this will be a recurring theme through out the test walkthrough)
Let's say that we wanted to make sure that the production plan sent was not zero.

        [Test]
        public void NewPricesTest()
        {
            var plan = executor
                .Do(() => bus.Publish(new Prices()))
                .Return(MessageMatcher<ProductionPlan>.Any(msg => msg.PlantId == Constants.PlantId))
                .When( new IMessageMatcher[]
                {
                    ConfirmationMatcher<Prices>.Any("Optimizer" , "New prices processed"),
                    MessageMatcher<Optimization>.Any(msg => msg.PlantId == Constants.PlantId),                   
                    MessageMatcher<ProductionPlan>.Any(msg => msg.PlantId == Constants.PlantId).WaitFor(TimeSpan .FromSeconds(5)),                   
                });
               Assert.That(plan.Match.Value, Is.Not.EqualTo(0));
        }
Simply return the matched production plan using the Return() method and assert on the contents.
But hey, I also want to make sure that the optimization is not zero.

        [ Test]
        public void NewPricesTest()
        {
            var plan = MessageMatcher<ProductionPlan >.Any(msg => msg.PlantId == Constants.PlantId);
            var opt = MessageMatcher<Optimization >.Any(msg => msg.PlantId == Constants.PlantId);
            executor
                .Do(() => bus.Publish( new Prices()))
                .Return()
                .When(new IMessageMatcher[]
                {
                    ConfirmationMatcher<Prices>.Any("Optimizer" , "New prices processed"),
                    opt,
                    plan.WaitFor(TimeSpan.FromSeconds(5)),                   
                });
            Assert.That(plan.Match.Value, Is.Not.EqualTo(0));
            Assert.That(opt.Match.Value, Is.Not.EqualTo(0));           
        }
As can be seen the Return() method simply acts as syntactic sugar, it doesn't make the test framework more expressive, but it will make it possible to write simple test cases with less code (the simplicity principle).
Okay we fixed the Optimizer and everything is running smoothly until one day when someone makes a commit that introduces a bug to the optimizer. It now runs two optimizations every time new prices are coming in. This seems a bit wasteful. It wastes cpu cycles on the optimizer and network traffic because two production plans are dispatched to the plant. The test doesn't fail, but something weird is happening. One of the other tests have started to fail:
