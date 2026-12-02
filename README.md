# Trip

Offline travel companion (PWA). The page contains no trip data; `data.enc` is AES-256-GCM encrypted
(PBKDF2-SHA256, 300k iterations) and is opened on the phone with a trip code that is not stored in this repo.
