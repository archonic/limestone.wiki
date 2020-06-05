Limestone has one subscription per user. This means every user pays for access to the application after their free trial period. If you're looking for one subscription per account in a multi-tenant setup, check out [Limestone Accounts](https://github.com/archonic/limestone-accounts).

Here is a list of user actions and the resulting change in state to the Stripe subscription, role of users and user convenience methods.

| User Action | Stripe Subscription | Role | `trialing?` | `trial_expired?` | `past_due?` |
| ---| --- | --- | --- | --- | --- |
| Registered (no plan specified) | Subscription created with status 'trialing'. | basic | true | false | false |
| Registered (Basic plan) | Subscription created with status 'trialing'. | basic | true | false | false |
| Registered (Pro plan) | Subscription created with status 'trialing'. | pro | true | false | false |
| Allow trial time to run out | Subscription status 'unpaid'. | removed | false | true | false |
| Subscribed before trial ends | Source added. Subscription status 'trialing'. | (unchanged) | true |  false | false |
| Trial expires while subscribed | Subscription status 'active'. | (unchanged) | false | false | false |
| Upgrades to Basic from Pro | Subscription status still 'active'. Proration invoice attempted immediately. | (unchanged) | (unchanged) | false | false |
| Downgrades to Pro from Basic | Subscription status still 'active'. Credit for prorated difference applied to customer immediately. | (unchanged) | (unchanged) | false | false |
| Invoice payment fails | Subscription status 'past_due' | (unchanged) | false | false | true |
| Invoice payment fails after grace period | Subscription status 'unpaid' | removed | false | false | true |
| Cancels account | Subscription status 'canceled'. `at_period_end` is not currently used. Cancellation happens immediately. | removed | (unchanged) | false | false |

To determine if a user is in good standing, you only really need to check their `role`. If it's not `removed`, they're in good standing.