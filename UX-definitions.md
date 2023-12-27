# Validation on inputs

Inputs get validated in following usecases:

### Client side
- On blur out of an input element (loosing focus state)
- If there's an initial value for an input element (value is not null)
- Before submitting the form, all elements of the whole form get validated

### Server side
- On reading the request body from a http request (post or put), all elements of the whole form get validated