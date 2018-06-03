# Introduction

There are a number of circumstances in which you might want to define custom behavior for your bot that doesn't fit into the confines of the extension framework. For example, you may want your bot to detect foul content or give your users the ability to add and use aliases in the bot. In either of these cases, you need your bot to examine every message coming to the channel and check if it matches certain characteristics. These are the kind of use cases that custom message handlers are designed to assist with.

# Custom Message Handlers by Example

Let's breakdown a simplified version of the karma extension supplied with the bot: