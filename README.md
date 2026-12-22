# Flight Ops

A split-flap style flight board: fare watches and booked trips, installable as a phone app.

This repo holds only the page. **It contains no trip data and must stay that way.** The page reads `flights.json` from a private repo, using a GitHub token saved in the browser on each device. Without a token it shows nothing.

- **Open it:** https://jpdupree.github.io/FlightTracking/
- **New device:** create a [fine-grained token](https://github.com/settings/personal-access-tokens/new) limited to the private data repo with **Contents: Read and write**, and paste it once.
- **Lock a device:** open + Add Trip and clear the token field. The saved copy of the board is erased too.
- **Offline:** the last board loaded on that device still opens.

Pages serves the `main` branch as is. To test locally, run `python -m http.server` here and open the address it prints.
