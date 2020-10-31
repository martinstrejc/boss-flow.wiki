5min. Tutorial
Checkout https://sourceforge.net/p/boss-flow/examples-source/ci/default/tree/
See XML file src/main/resources/flow-xml/5min-example-flow.xml
See class cz.wicketstuff.boss.flow.examples.service.impl.BossFlowControllerServiceImpl. That class contains all possible annotations and
method's declarations those are expected by the annotations.
This is a 5 minute example to easy understand mixed annotation support of BOSS Flow on a common case of e-shop basket and order flow
control.
There is a common understandable example. Let's an e-shop with basket. There's ever just one item in the basket. Each item has its price and
there can be once or more pieces of the same item in the basket. The basket shows the total price that is item price multiplies pieces. It is
possible to pay by card, PayPal or cash. So it is possible to decide how to pay. If you pay by Card, you're asked for card number and pin. There
are just one valid combination of card no. and pin, that's just for testing. If you pay correctly, you finish the payment and you can order a new item.
Otherwise you returns back to choose payment type. Nearly anywhere you can cancel the current operation that means cancel the order or
cancel the payment method.
See the commented pseudo UML diagram to understand steps.
The corresponding flow XML is the following.
5min-example-flow.xml
<?xml version="1.0" encoding="UTF-8"?>
<flowDescriptor xmlns="http://www.wicketstuff.cz/p/boss-flow/flowXmlModel"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://www.wicketstuff.cz/p/boss-flow/flowXmlModel
http://www.wicketstuff.cz/p/boss-flow/boss-flow-VERSION.xsd">
<flowId>12</flowId>
<flowName>5min-example-flow</flowName>
<flowDescription>The 5 minute Tutorial with Shopping Basket</flowDescription>
<viewState name="ShowBasket" defaultInitialState="true">
<transition refName="toChoosePayment" defaultNext="true" />
<transition refName="toCancelled" />
<viewName>cz.wicketstuff.boss.flow.examples.wicket.page.ShowBasketPage</viewName>
</viewState>
<viewState name="ChoosePayment">
<transition refName="toSwitchPaymentType" defaultNext="true" />
<transition refName="toShowBasket" defaultPrevious="true" />
<transition refName="toCancelled" />
<viewName>cz.wicketstuff.boss.flow.examples.wicket.page.ChoosePaymentPage</viewName>
</viewState>
<viewState name="CashPayment">
<transition refName="toJoinFinishedPayment" defaultNext="true" />
<viewName>cz.wicketstuff.boss.flow.examples.wicket.page.CashPaymentPage</viewName>
</viewState>
<viewState name="PaypalPayment">
<transition refName="toJoinFinishedPayment" defaultNext="true" />
<viewName>cz.wicketstuff.boss.flow.examples.wicket.page.PaypalPaymentPage</viewName>
</viewState>
<viewState name="CardPayment">
<transition refName="toJoinFinishedPayment" defaultNext="true" />
<viewName>cz.wicketstuff.boss.flow.examples.wicket.page.CardPaymentPage</viewName>
</viewState>
<viewState name="Overview" finalState="true">
<viewName>cz.wicketstuff.boss.flow.examples.wicket.page.OverviewPage</viewName>
</viewState>
<viewState name="Cancelled" finalState="true">
<viewName>cz.wicketstuff.boss.flow.examples.wicket.page.CancelledPage</viewName>
</viewState>
<conditionState name="SuccessfulPaymentCondition">
<conditionExpression>isPaymentSuccessful</conditionExpression>
<thenTransition refName="toOverview"/>
<elseTransition refName="toChoosePayment"/>
</conditionState>
<switchState name="SwitchPaymentType">
<switchExpression>paymentDecision</switchExpression>
<defaultTransition refName="toChoosePayment"/>
<switchCase caseValue="CASH">
<transition refName="toCashPayment"/>
</switchCase>
<switchCase caseValue="PAYPAL">
<transition refName="toPaypalPayment"/>
</switchCase>
<switchCase caseValue="CARD">
<transition refName="toCardPayment"/>
</switchCase>
</switchState>
<joinState name="JoinFinishedPayment">
<nextTransition refName="toSuccessfulPaymentCondition"/>
</joinState>
<transition name="toShowBasket" targetStateName="ShowBasket" />
<transition name="toChoosePayment" targetStateName="ChoosePayment" />
<transition name="backToChoosePayment" targetStateName="ChoosePayment" />
<transition name="toCashPayment" targetStateName="CashPayment" />
<transition name="toPaypalPayment" targetStateName="PaypalPayment" />
<transition name="toCardPayment" targetStateName="CardPayment" />
<transition name="toOverview" targetStateName="Overview" />
<transition name="toSuccessfulPaymentCondition"
targetStateName="SuccessfulPaymentCondition" />
<transition name="toSwitchPaymentType" targetStateName="SwitchPaymentType" />
<transition name="toJoinFinishedPayment" targetStateName="JoinFinishedPayment" />
<transition name="toCancelled" targetStateName="Cancelled" />
</flowDescriptor>
