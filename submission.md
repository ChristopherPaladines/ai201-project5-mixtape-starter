Submission:

## AI Usage ##

I used Claude throughout this project, mainly for codebase navigation and for actually understanding the bugs instead of just copy-pasting a fix.

Orientation (Milestone 1): I went through models.py and each service file myself and told Claude what I found. Claude helped me organize that into the codebase map and pointed out a few things I hadn't fully connected yet — like how playlist_entries isn't just a join table, it also stores position, added_by, and added_at, which ended up mattering later.

Finding the bugs: For Issue #4, I actually spotted the missing notification call myself while reading notification_service.py — I noticed rate_song() never called create_notification() even though add_to_playlist() right above it did. Claude confirmed that was a solid lead and helped me compare the two functions side by side to make sure I wasn't missing something.

For Issue #5, I noticed the songs[:-1] slice looked wrong just from reading the function, and I walked through with Claude exactly why: the query already orders everything correctly by position, so slicing off the last item just throws away the most recently added song for no reason.

For Issue #1, this one took the most back-and-forth. I didn't understand at first why weekday() != 6 was breaking things, so Claude had me trace it manually with real dates instead of just explaining it — I worked out that days_since_last == 1 was True but today.weekday() != 6 was False on a Sunday, and since it's an and, one False fails the whole condition. I got tripped up a couple times mixing up what the numbers meant (thinking Sunday was 7 instead of 6, confusing the day-count with the weekday-number), but tracing it step by step with actual numbers is what made it click.

Reproducing and verifying: For all three bugs, I ran things myself in flask shell before and after each fix (checking real data, not just trusting the code) — Claude walked me through the exact commands to use, and I ran into a few real gotchas along the way (forgetting to restart the shell after editing a file so it kept running the old code, and mixing up when I was in the Python shell vs. just my regular terminal, which caused a bunch of SyntaxError/command not found messages I had to work through).

Where I checked things myself instead of just trusting Claude: I double-checked my own reproduction numbers a couple times when something looked off (like second-guessing whether 6 vs 7 songs made sense), and made sure I understood why a fix worked before committing it, not just that the output matched.

Commits: I made a separate commit for each of the 3 bug fixes on bugfix/mixtape, though I did miss committing the playlist fix at first — caught it later with git status before wrapping up.

Codebase Map

Main Files


app.py — Flask app factory and DB setup.
models.py — Defines all SQLAlchemy models: User, Tag, Song, ListeningEvent, Rating, Playlist, Notification. Also 3 association (join) tables: friendships (many-to-many, symmetric user-to-user), song_tags (many-to-many song-to-tag), and playlist_entries (many-to-many playlist-to-song, but with extra columns: position, added_by, added_at — so songs in a playlist have explicit order and metadata, not just insertion order). User tracks listening_streak and last_listened_at directly on the row.
routes/songs.py — song sharing, search, rating routes.
routes/playlists.py — playlist creation and song management routes.
routes/users.py — user profiles, streaks, notifications routes.
routes/feed.py — friends listening now / activity feed routes.
services/streak_service.py — Handles streak logic. record_listening_event() creates a ListeningEvent row and calls update_listening_streak(). update_listening_streak() compares now.date() to the user's last_listened_at.date(): 0 days = no change, 1 day = increment, anything else = reset to 1. get_streak() just returns the current streak int.
services/feed_service.py — friends listening now feed logic (not yet read in detail).
services/search_service.py — song search logic (not yet read in detail).
services/notification_service.py — notification creation and retrieval (not yet read in detail).
services/playlist_service.py — playlist retrieval logic (not yet read in detail).


Data Flow Example: rating a song


POST /songs/<song_id>/rate hits routes/songs.py.
That route calls notification_service.rate_song(user_id, song_id, score).
rate_song() validates the score (1–5), looks up the Song and User, then checks for an existing Rating row for that user+song pair. If one exists, it updates the score; otherwise it creates a new Rating row. Commits and returns the Rating.
Notably: rate_song() never creates a Notification row anywhere in the function — it only touches the Rating table. Confirmed by comparing to add_to_playlist() in the same file: that function calls create_notification() after appending the song to the playlist, but rate_song() has no equivalent call at all. Same pattern (check the actor isn't the song's own sharer, then call create_notification()) exists in add_to_playlist() but is simply missing from rate_song(). This is a strong root-cause candidate for Issue #4 — not a typo, a missing step.


notification_service.py also has get_notifications() (fetches a user's notifications, newest first, optional unread-only filter) and mark_as_read().

Pattern noticed: routes don't contain logic directly — every route delegates to a matching service function. Bugs live entirely in the services/ layer, per the README. Also noticed: despite its name, notification_service.py contains rate_song(), which is really rating-storage logic, not notification logic — a slightly confusing organization choice worth remembering when navigating. Another pattern: docstrings aren't always trustworthy — get_playlist_songs()'s docstring says "returns all songs" but the code slices off the last one.

Chosen Bugs (Milestone 1 complete)


Issue #1 — streak resets on Sunday. Lead: today.weekday() != 6 condition in update_listening_streak().
Issue #4 — no notification on rating. Lead: rate_song() in notification_service.py never calls create_notification(), unlike add_to_playlist() in the same file which does.
Issue #5 — last playlist song missing. Lead: get_playlist_songs() in playlist_service.py returns songs[:-1], slicing off the most recently added song.


Reproductions (Milestone 2)

Issue #5 — reproduced ✅


Used flask shell with playlist ID 2f869a56-3e18-40f6-a989-2dd74e2bf51c (existing seed data, no new data needed).
playlist_service.get_playlist_songs(playlist_id) returned 6 songs.
Direct count against the join table — db.session.query(playlist_entries).filter_by(playlist_id=playlist_id).count() — returned 7.
Confirms the function is dropping exactly one real row that exists in the database. Matches the reported behavior (playlist says N, shows N-1).


Issue #4 — reproduced ✅


Used flask shell. Rated song 29b95cce-a190-41f6-b26f-7e97dbe925ee ("Midnight Drive," shared by user dab942f4-...) as a different user, ba33add7-..., via notification_service.rate_song(...).
Confirmed the rating was saved — it returned <Rating e3c14d46-9c27-4015-9123-f3644f0084ba>.
Checked the sharer's notifications with get_notifications("dab942f4-...") — only one notification exists, and it's an old song_added_to_playlist one from seed data. No song_rated (or similar) notification was created.
Confirms: the rating is saved correctly, but no notification is generated for it — matching the reported bug exactly.


Issue #1 — reproduced ✅


Used flask shell. Grabbed user nova (starting listening_streak = 7).
Manually set nova.last_listened_at to Saturday, July 11, 2026 and committed.
Called update_listening_streak(user, sunday) directly with sunday = datetime(2026, 7, 12, ...), simulating a listen the very next day.
Expected (correct) result: streak increments to 8, since the two dates are exactly 1 day apart.
Actual result: user.listening_streak came back as 1 — the streak was reset instead of incremented, because today (Sunday) is weekday() == 6, which fails the != 6 condition in the elif, forcing the code into the else reset branch.
Confirms the bug matches kenji's report exactly.


Issue #5 — The last song in a playlist never shows up


How I reproduced it: Used flask shell with an existing seed playlist (2f869a56-3e18-40f6-a989-2dd74e2bf51c). Called get_playlist_songs() and got 6 songs back. Directly counted rows in the playlist_entries join table for that same playlist — got 7. The mismatch confirmed one real song was being dropped.
How I found the root cause: Read through get_playlist_songs() in playlist_service.py. The query itself (join + filter + order by position) was correct and returned all songs in the right order. The final return line, [song.to_dict() for song in songs[:-1]], used a slice that excludes the last element of the list.
The root cause: songs[:-1] is Python slice syntax meaning "everything except the last item." Since the query already orders songs ascending by position, the last item in the list is always the most recently added song. That song was being silently excluded before the response was returned, even though the database and query both had it correctly.
My fix: Removed the slice, changing songs[:-1] to songs, so every song returned by the query is included in the response. Verified in flask shell: get_playlist_songs() now returns 7 songs (matching the join table count), including "Free Throws," the previously-missing most-recent song.
Side-effect check: Reviewed get_playlist() and get_user_playlists() in the same file — neither touches the songs list or depends on the old count, so the fix is isolated to this one function.


Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it


How I reproduced it: Used flask shell. Rated song "Midnight Drive" (shared by user dab942f4-...) as a different user (ba33add7-...) via notification_service.rate_song(...). Confirmed the rating saved successfully (returned a Rating object). Checked the sharer's notifications with get_notifications() — only an old song_added_to_playlist notification from seed data existed; no notification was created for the rating.
How I found the root cause: Read notification_service.py. Compared add_to_playlist() (which correctly notifies) against rate_song() (which doesn't). add_to_playlist() ends with a check — if song.shared_by != added_by_user_id — followed by a call to create_notification(). rate_song() has no equivalent block at all; it only creates/updates a Rating row and returns.
The root cause: rate_song() was missing an entire step present in the sibling function add_to_playlist() — it never called create_notification() after saving the rating. Not a typo or wrong condition; the notification-creation logic simply didn't exist for this code path, even though the same file already had the correct pattern to copy right next to it.
My fix: Added a check-and-notify block to the end of rate_song(), mirroring add_to_playlist()'s pattern: if the rater isn't the song's own sharer, call create_notification() with notification_type="song_rated" and a message naming the rater, song, and score. Verified in flask shell (after restarting the shell to load the edited file): rating the song now produces a new song_rated notification for the sharer, alongside the pre-existing seed notification.
Side-effect check: The added block only runs after the existing db.session.commit() for the rating, so it doesn't change how ratings are saved or updated. Checked get_notifications() and mark_as_read() in the same file — neither needed changes, since they just read/update existing notification rows regardless of how those rows were created.


Issue #1 — My listening streak keeps resetting


How I reproduced it: Used flask shell. Set user nova's listening_streak to 7 and last_listened_at to Saturday, July 11, 2026. Called update_listening_streak(user, sunday) directly with a simulated now of Sunday, July 12 — one calendar day later. Expected the streak to become 8; instead it came back as 1.
How I found the root cause: Read update_listening_streak() in streak_service.py. Traced the elif condition: days_since_last == 1 and today.weekday() != 6. Manually calculated both parts for the Saturday→Sunday case: days_since_last was 1 (True), but today.weekday() on a Sunday returns 6 (since Python numbers weekdays Monday=0 through Sunday=6), making 6 != 6 False. Since and requires both sides true, the whole condition failed, sending execution to the else branch that resets the streak to 1.
The root cause: The elif branch required not just "exactly one day passed" but also "today isn't a Sunday," with no valid reason for the second condition. Since streaks are meant to track consecutive calendar days regardless of which weekday they fall on, this extra Sunday check broke the very case it should have allowed — any time a user's daily streak crossed into a Sunday, the correct 1-day gap was overridden by the false weekday check, wiping the streak instead of incrementing it.
My fix: Removed the unnecessary weekday condition, changing elif days_since_last == 1 and today.weekday() != 6: to elif days_since_last == 1:. Verified in flask shell (after restarting the shell to load the edited file): repeating the same Saturday→Sunday scenario now correctly increments the streak from 7 to 8, instead of resetting to 1.
Side-effect check: Reviewed the rest of update_listening_streak() — the days_since_last == 0 (same-day, no change) and else (more than 1 day passed, reset) branches are untouched and still behave the same for non-Sunday cases, since the only change removed an always-incorrect extra condition on the increment path.