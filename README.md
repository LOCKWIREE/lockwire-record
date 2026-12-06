# LOCKWIRE · the record

Every Lock LOCKWIRE has published, losses included. The record is
[`public/record.json`](public/record.json), and this repo's history is the
proof.

**Before its game starts**, a Lock is only a SHA-256 hash and the time it was
sealed. The hash fixes the bet (book, market, side, price and time) together
with a random nonce, so the bet can't be read from the hash or changed later.

**From kickoff**, the whole bet is in the record, then its closing line and
its final score. Hash it again and it matches. The Record page on the LOCKWIRE
site does this with Verify, or by hand, with the Lock's own values (keys in
this order, no spaces):

```sh
printf '%s' '{"book":"…","market":"…","nonce":"…","price":…,"side":"…","ts":"…"}' | shasum -a 256
```

**Nothing comes off.** Every change is a commit here, pushed as it happens,
and GitHub logs every push (this repo's Activity page), so anyone can check
that a Lock's hash went public before its game started.

A Lock is a side that's plus EV at its best price under every method of
taking out the vig. That's an estimate, not a promise: Locks lose too.

21+ · Not betting advice · No bets placed here · Gambling problem? Call 1-800-GAMBLER.
