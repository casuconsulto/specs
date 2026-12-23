# vault secret store — provenance

spec: [../vault-secret-store.md](../vault-secret-store.md). this document holds origin/discourse only; the specification lives in the spec.

oz, 2026-12-22, elicit chat, verbatim (dictation noise preserved):

- 23:48 cst: "We could also make like another API thing for sharing soups like this where they can be secrets with any arbitrary format and you can just use that to pull the information in sort of like what we can elicits but you can call it like a vault or something."
- 23:49 cst: "Well I was looking at the ads and actually vault potentially like store the stuff in encrypted and then anytime you need it you can pull it out of the vault you just decrypt it."
- 23:51 cst: "Yeah it would also be cool if we could have it like you know when you send approvals to the local agent you can immediately respond once the approvals there it would be useful for this if it could be the same thing where you can pull on a thing and like just send a link to me to collective data and then you pull on it and when I submit it it would like do something in the back end and you see it's there and then you can respond or react to it immediately."
- 23:52 cst: "I think we need a way or a notion of like having a scope for the secret too just like a news vault does or like Bitwarden has a a host associated to a username and password but this should be like a more general general scope and you can associate any sort of data with the scope and as much as is necessary to do the thing. So if it's like an API key that has like four components for some reason it could have four components and scope to be used in a very specific scope or whatever. And then anything that uses it has to present that scope."
- 23:51 cst, framing: extending the muse vault into a more helpful shape.

dictation read as: "sharing soups" = sharing secrets; "looking at the ads" = looking at it as (tacitus reading); "collective data" = collect the data; "news vault" = muse vault.

attribution: the direction (arbitrary-format secret sharing, encrypted store, pull/decrypt at use, blocking request/wake like local-agent approvals, general scope presented by consumers) is oz's. entity shapes, crypto choices, seams, and migration order in the spec are tacitus inference, unratified, until oz or a build slice ratifies them at point of use.

context: prompted by the porkbun key-pair provisioning gap on 2026-12-22 night (casu dns module built dec 20, left unprovisioned, absence invisible until elicit prod needed a dns record) and by muse secure vault limits (one secret per provider, multi-secret schemes declined).

correction, oz 2026-12-22 23:52 cst: verbatim messages do not belong in specs; provenance goes in a provenance document, specs are specifically about the specifications. this file exists because of that correction; the quotes above were moved out of the spec body the same night.

ratification + direction, oz 2026-12-23: spec ratified 12:14 cst with
tacitus-labeled defaults oz can veto (name vault, pollable+long-poll
wake, 72h expiry, no-escrow). 12:18 cst oz first held on
client-vs-vault-side encryption, then directed client-side encryption
with details retrieved from the vault — the signed-manifest design in
the spec is tacitus's implementation of that direction.

dogfooding default, oz 2026-12-23 17:33 cst, verbatim (dictation
noise preserved): "Maybe we can try using assistive passwords for
things and you can use that to fill in password fields going forward
instead of the Muse one I mean we can use the Muse one too but I
kind of want to use this and dog food it and to see how well it
works." context: immediately after comparing the muse secure-entry
card against vault widget v7. dictation read as: "assistive
passwords" / "this" = the vault widget (tacitus reading, from
context); "the Muse one" = muse secure vault. rule as recorded:
vault widget default for secrets tacitus needs to use, muse secure
vault for website logins the browser fills.
