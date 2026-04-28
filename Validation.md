Validation is the only time in Foundation where you sit across from the 
customer. You bring two things: your Define statement and your prototype. 
Nothing else.

This is not a design meeting. It should be thought as a requirements workshop, it is a 
single question asked out loud: _"Is this the problem we are solving?"_

# The Meeting
Walk them through both. State the problem as you defined it, show the page, 
and let them react. Your job is to listen and not to defend and not to explain 
further.

The whole team should be present. Not because their voices necessarily needs to be heard, but to hear the answer 
firsthand. Secondhand feedback is how misunderstandings survive.

If the meeting runs longer than an hour, you are not validating — 
you are designing. Wrap it up and reconvene with a clearer prototype.

# When They Say Yes
You are ready to move on to Template. The Foundation is set — you know who 
the user is, what their problem is, and that a solution in that direction 
makes sense to them. Everything from here is execution.

# When They Say No
How far back you go depends on how wrong you were.

```mermaid
flowchart TD
    A[Customer says no] --> B{What went wrong?}
    B -->|"This isn't my problem"| C[Back to Empathize]
    B -->|"Direction is off"| D[Back to Define]
    B -->|"Drawing makes no sense"| E[Back to Prototype]
    C --> F[Most expensive — you misunderstood the user]
    D --> G[Common case — reframe the problem]
    E --> H[Cheapest fix — redraw and reconvene]
```

If you are unsure which branch — go back one step further than you think 
you need to. It is cheaper to redo a Define statement than to build the 
wrong thing.