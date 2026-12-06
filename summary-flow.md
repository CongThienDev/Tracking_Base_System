# Flow in one page

Tracking_Base_System is the central service that receives tracking events, stores one canonical copy, and then
forwards it to Meta, Google and TikTok.

1. Other apps and websites send events to `POST /track`.
2. The API validates the payload, creates or keeps the `event_id`, and deduplicates.
3. The event is stored in the database as the source of truth.
4. A delivery job is put on the queue.
5. The worker picks up the job, sends it to each destination, and records `queued` / `success` / `failed`.
6. The frontend console lists events, filters them, shows details, and replays failed deliveries.
