Here are answers to some frequently asked questions about Philadelphia.

### How do I send a custom Logon message?

Construct the custom Logon message by hand and use the `FIXSession#send` method instead of the `FIXSession#sendLogon` method.

### How do I send custom header tags?

After invoking `FIXSession#prepare` you can add custom header tags to the message by hand.

### I got a "Too long value" exception. What should I do?

Increase the field capacity using the `FIXConfig.Builder#setFieldCapacity` method. It should be set to a value large enough to contain the longest value you might encounter.

### I got a "Too many fields" exception. What should I do?

Increase the maximum number of fields using the `FIXConfig.Builder#setMaxFieldCount` method. It should be set to a value large enough to contain the maximum number of fields you might encounter in a message.