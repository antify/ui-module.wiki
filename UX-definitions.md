# Validation on inputs

Inputs get validated in following usecases:

## Client side
- If there's an initial value for an input element (value is not null and not in skeleton state)
- If there's an initial value for an input element after skeleton loading finished (value is not null)
- On blur out of an input element (loosing focus state). (This prevent showing to early to mutch errors)
- On value change if the current state is an error state (This gives the user an instant feedback that he solved the problem) (Following the "[Reward early, punish late pattern](https://medium.com/wdstack/inline-validation-in-forms-designing-the-experience-123fb34088ce)")
- Before submitting the form, all elements of the whole form get validated

## Server side
- On reading the request body from a http request (post or put), all elements of the whole form get validated