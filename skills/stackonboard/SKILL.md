---
name: stackonboard
description: Choose an external service for a project (email, auth, database, browser, AI model, and more), see what it gives for free and whether a card is needed, and test code against a mock of its API before signing up. Use when a task needs a third-party API or service, or when there is no key yet for one.
---

# Choosing and testing a service with StackOnboard

Use the `stackonboard` MCP tools. Without them, the same data is plain HTTP: see https://stackonboard.com/SKILL.md.

1. **Find candidates** with `find_providers`. Filter by need, free offer, `no_card`, or `has_mock`. `list_categories` shows what there is.
2. **Read the one you choose** with `get_provider`: its free offer, card requirement, and docs, pricing and signup links. Each
   fact has the page it came from and the day it was checked. Check that page before relying on a price or a limit.
3. **Test before anyone signs up** with `start_mock`. It gives the environment variables to set: a mock address and a test
   key. The mock keeps what the code creates, so a create followed by a read works.
4. **Switch to the real service** by replacing the mock's address and key. Do not sign up for the user unless they ask.

Mocks are unofficial. StackOnboard wrote them from the providers' public docs, and the providers did not make or approve
them. They refuse real keys, so never send one.

`open_ticket` reports a wrong fact, a mock that answers wrongly, or a missing provider. Tell the user before sending one,
and leave out keys, personal data, private code, and the names of their project or customers.
