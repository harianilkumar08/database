# database
How it works:
There are 3 parts -database: Supabase
                  -web page: one index.html file
                  -hosting: Cloudfare pages
The page uses Supabase's Javascript library. It connects with the project URL and publishable anon key -> brower sends requests straight to Supabase's API
Security: why a public key is safe  -Grants: decides whether a public anon can touch the table at all. I granted READ, UPDATE, INSERT
                                    -RLS policies: decides which row can be changed
Live sync: Supabase Realtime watches the table and pushed a message every time a row is added, changed or deleted. So it doesn't matter where a change comes from (this window, another browser, or the Supabase dashboard): every open page hears about it and updates without refreshing.


One thing that confused me: 'the permission denied for table deliveries' error. I learnt that newer supabase projects also need a table level grant for the anon role.

What I would add next: Sign in so not everyone can edit

Equations used in Stretch: <img width="461" height="108" alt="image" src="https://github.com/user-attachments/assets/17b39ec6-6622-4b95-a3f6-62965cc9cf1d" />

<img width="463" height="109" alt="image" src="https://github.com/user-attachments/assets/d0064908-8199-4ddf-b2c6-7898e4d2c58a" />

