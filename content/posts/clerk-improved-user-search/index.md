+++
date = '2026-12-18T15:06:26-05:00'
title = 'Cross-Post: Improving User Search at Clerk'
+++

I want to re-share a technical blog post I wrote for my employer
[Clerk](https://clerk.com) on improving users search. This is some of the most
interesting engineering work I've done recently. It focuses on three challenges:

1. Speeding up fuzzy Postgres searches by building a trigram prefilter in Go:
   For searches where the Postgres query planner isn't keeping up, we keep our
   own metrics of trigram frequency and use this to make sure Postgres's
   GIN trigram index only checks the highest-value posting lists. I've joked
   that this was like Leetcoding at work: Decomposing a problem, using two
   different kinds of searches, sliding windows, etc.
2. Speeding up deep offset searches by building a server-side Redis cache of
   saved cursors.
3. Where even the trigram prefilter falls down, moving some user searches to an
   external store in turbopuffer while keeping results fresh.

Check out all the details here: [How We Improved User Search](https://clerk.com/blog/improving-user-search). Disclaimer: I used LLMs to work on the technical blog post. Posts on my personal blog are all exclusively hand-written.
