Here are answers to some frequently asked questions about Philadelphia.

### How do I send a custom Logon message?

Construct the custom Logon message by hand and use the `FIXSession#send` method instead of the `FIXSession#sendLogon` method.

### I got a "Too long value" exception. What should I do?

Increase the field capacity using the `FIXConfig.Builder#setFieldCapacity` method. The field capacity should be set to a value large enough to contain the longest value you might encounter.

### I got a "Too many fields" exception. What should I do?

Increase the maximum number of fields using the `FIXConfig.Builder#setMaxFieldCount` method. The maximum number of fields should be set to a value large enough to contain the maximum number of fields you might encounter in a message.