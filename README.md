# database
How it works:
There are 3 parts -database, Supabase
                  -web page, one index.html file
                  -hosting: Cloudfare pages
The page uses Supabase's Javascript library. It connects with the project URL and publishable anon key -> brower sends requests straight to Supabase's API
Security: why a public key is safe  -Grants: decides whether a public anon can touch the table at all. I granted READ, UPDATE, INSERT
                                    -RLS policies: decides which row can be changed
Live sync: Supabase Realtime watches the table and pushed a message every time a row is added, changed or deleted. So it doesn't matter where a change comes from (this window, another browser, or the Supabase dashboard): every open page hears about it and updates without refreshing.


One thing that confused me:

What I would add next:

