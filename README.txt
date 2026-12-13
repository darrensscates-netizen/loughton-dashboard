LOUGHTON OPERATIONS DASHBOARD
=============================

A single-file, wall-mounted information dashboard designed for an Amazon Fire
tablet. One screen shows the London Underground line status, Loughton
westbound Central line departures, live Elizabeth line trains from Stratford
to Shenfield, and a rain radar with the local temperature.

There is no server, no build step, no framework and no API keys. The whole
dashboard is one file: index.html. Open it in a browser and it runs.

Current version: V31 (see the small version label at the bottom-right of the
screen, the <title>, and the "dashboard-version" meta tag in the file).


-------------------------------------------------------------------------------
1. WHAT IT SHOWS
-------------------------------------------------------------------------------

A single page with four panes:
  - TUBE STATUS      Service status for chosen London Underground / Elizabeth
                     lines. When a line is not running a good service, TfL's
                     own text description of the problem is shown in grey
                     under it (up to two lines, shortened if longer).
  - LOUGHTON WESTBOUND  Next westbound Central line trains from Loughton.
  - STRATFORD > SHENFIELD  Live Elizabeth line departures from Stratford to
                     Shenfield (via Romford), with minutes until each train
                     is due, the platform and the expected clock time.
  - RAIN RADAR       Live rainfall radar over a dark map, centred on your
                     location, with 25 and 50 mile range rings. The current
                     local temperature (Celsius) is shown in the pane title.

The header shows the clock, the date and a NEXT REFRESH countdown (seconds until
the Loughton and Elizabeth line boards next update). The LIVE BRIEF bar at the bottom shows
the current status of each data feed (Tube status, Loughton, Elizabeth line,
rain radar, weather) as Live, Cached or Unavailable, in green, amber or red.

Each pane header shows "Last updated: HH:MM" for its data (and "(cached)" if
it is showing saved data because the service could not be reached).

Every feed keeps its last good result. If a service is unreachable, the panel
keeps showing that result marked "(cached)", but ONLY if it is less than one
hour old (setting cacheMs). After that the panel is cleared and shows
"unavailable", so out-of-date information is never presented as current.


-------------------------------------------------------------------------------
2. DATA SOURCES (all free, no keys needed)
-------------------------------------------------------------------------------

  Weather        Open-Meteo (temperature) api.open-meteo.com
  Tube / trains  Transport for London     api.tfl.gov.uk
  Rain radar     RainViewer               api.rainviewer.com, tilecache.rainviewer.com
  Map            Esri World Dark Gray     server.arcgisonline.com

If your home network uses a DNS filter, Pi-hole or firewall, allow the domains
in the right-hand column.

Please respect the terms and rate limits of these free services. Do not lower
the refresh intervals dramatically.


-------------------------------------------------------------------------------
3. INSTALLING IT
-------------------------------------------------------------------------------

Option A - GitHub Pages (easiest to maintain)
  1. Put index.html in a GitHub repository.
  2. Repository Settings > Pages > Deploy from a branch > main / root > Save.
  3. After a minute your dashboard is at
         https://YOUR-USERNAME.github.io/YOUR-REPO/
  4. Use that address as the start page on the tablet (see section 4).
     Edit the file on GitHub and the tablet picks up the change on its next
     reload.

Option B - local file
  1. Copy index.html onto the tablet's storage.
  2. Open it in the tablet's browser using its file:// address.
  It works this way, but updating means copying the file again.

Wi-Fi: there is NO Wi-Fi setting in the dashboard code. The tablet simply needs
a working internet connection. Join your Wi-Fi in the tablet's own settings
(Settings > Wi-Fi). If the connection drops, the dashboard retries
automatically, and reloads its data as soon as the network returns.


-------------------------------------------------------------------------------
4. FIRE TABLET KIOSK SETUP
-------------------------------------------------------------------------------

Menu names vary a little between Fire OS versions, so treat these as a guide.

Power and screen
  1. Keep the tablet plugged in. It will run continuously, so use a good
     charger. Check the battery now and then, since constant charging at
     full brightness is hard on a battery.
  2. Turn on Developer Options:
        Settings > Device Options > About Fire Tablet
        Tap "Serial Number" 7 times.
        Go back to Device Options > Developer Options.
  3. In Developer Options, turn on "Stay Awake". This keeps the screen on
     whenever the tablet is charging.
  4. Settings > Display: set a fixed brightness you are happy with, turn
     adaptive brightness off, and set the longest screen timeout as a backup.
  5. Lock the orientation (swipe down from the top and set Auto-Rotate to
     locked while the tablet is held the way you want it). The dashboard
     adapts to landscape or portrait; landscape is the main design.

Lock screen and interruptions
  6. Settings > Security & Privacy (or Lock Screen): remove any passcode so the
     dashboard is never hidden behind a lock screen.
  7. Turn on Do Not Disturb so notifications do not pop up over the display.
  8. Optional: switch off automatic system and app updates so the tablet does
     not restart or change behaviour unexpectedly. Check for updates manually
     now and then.

The browser
  Option 1 - Silk (the built-in browser)
     - Open your dashboard address and set it as the homepage.
     - Use the browser's full-screen / hide-toolbar option if your version
       has one.
     - Simple, but it can drift back to the normal browser interface and does
       not reload itself.

  Option 2 - Fully Kiosk Browser (recommended)
     - Install the Fire edition from fully-kiosk.com. Some kiosk features
       need its paid PLUS licence; the basic version covers a lot of this.
     - Useful settings (names may vary slightly by version):
         Web Content Settings   Start URL = your dashboard address
         Device Management      Keep Screen On = ON
                                Screen Brightness = a fixed value
         Web Auto Reload        Reload on network reconnect = ON
                                Auto reload on idle / periodically = optional,
                                e.g. once a day, to clear out any stuck state
         Kiosk Mode (PLUS)      Lock the tablet to the dashboard
         Launch on boot         ON, so it recovers after a power cut
     - Fully Kiosk also has screen on/off scheduling options if you do not
       want the display on overnight.

Troubleshooting the tablet
  - Screen goes to sleep: check Stay Awake, and that the tablet is charging.
  - Page stuck or blank: reload the page, or set Fully Kiosk to reload on a
    schedule.
  - A panel says "unavailable": check the LIVE BRIEF bar at the bottom, then your
    Wi-Fi and any DNS filtering.


-------------------------------------------------------------------------------
5. CHANGING IT FOR YOUR OWN LOCATION
-------------------------------------------------------------------------------

All the settings are inside index.html. Use your editor's Find to locate each
item below.

5.1 Your coordinates  (search for:  var C={ )
    Near the top of the <script> is a settings object called C:

        lat:51.6517, lon:0.0558,

    Replace these two numbers with your own latitude and longitude. This one
    pair centres the weather and the rain radar. To find
    them, look up your postcode on a site such as postcodes.io or right-click
    your house in Google Maps.

5.2 Time zone and language  (search for:  Europe/London  and  en-GB )
    "Europe/London" appears in the clock, date and timestamp code, and as
    "Europe%2FLondon" in the weather request. Replace every occurrence with
    your own zone (for example "America/New_York" and "America%2FNew_York").
    "en-GB" controls date/time wording, and the <html lang="en-GB"> tag. Change
    to, say, "en-US". The clock is 24-hour; set hour12:true for a 12-hour
    clock.

5.3 Temperature units  (search for:  deg(  and  °C )
    The dashboard shows Celsius. For Fahrenheit, add
    "&temperature_unit=fahrenheit" to the Open-Meteo address in the weather()
    function and change the "°C" text to "°F".

5.4 Local names on screen  (search for:  LOUGHTON )
    Change "Loughton Dashboard" in the <title>, "LOUGHTON OPERATIONS DASHBOARD"
    in the header, the "LOUGHTON WESTBOUND" panel title and the "LOUGHTON" text
    shown beside the temperature in the radar title (search for:  LOUGHTON ).

5.5 (no longer used)
    Headlines were removed in V28. The file cloudflare-worker.js is no longer
    needed and can be deleted from your repository.

5.6 London Underground lines  (search for:  lines: )
    C.lines lists the lines in the TUBE STATUS panel, using TfL line ids, e.g.
    "bakerloo", "central", "circle", "district", "elizabeth",
    "hammersmith-city", "jubilee", "metropolitan", "northern", "piccadilly",
    "victoria", "waterloo-city", "dlr", "london-overground".
    Two more things must match if you change the list:
      - the order list in renderTfl() (search for:  elizabeth:0 ) which sets
        the display order; add each line id with a number
      - the colour for each line in the style section (search for:  --central ).
        Add a colour variable and a matching CSS class for each new line.

5.7 Station board  (search for:  940GZZLULGN )
    This is the TfL id for Loughton station. Find yours at
        https://api.tfl.gov.uk/StopPoint/Search?query=YOUR+STATION&modes=tube
    The board keeps only trains going one way. That is the text
    direction==="inbound" (towards central London from Loughton). Change it to
    "outbound" for the other direction, and edit the "LOUGHTON WESTBOUND"
    title and the "Westbound" fallback label.

5.8 (no longer used)
    The bus panel was removed in V28.

5.9 Outside London
    The Tube, station and train panels use the Transport for London service and
    only work in Greater London. Elsewhere, replace those panels with data
    from your own local transport provider, or delete them. The
    rain radar and temperature work anywhere.

5.10 Rain radar  (search for:  r50  and  [25,50] )
     The radar is centred on C.lat / C.lon. The pane is sized so the 50 mile
     ring nearly fills the shorter side. To change the range, edit the
     constant 50 in the r50 line and the [25,50] ring list, plus the
     "RAIN RADAR . 50 MILES" title. The map and radar are drawn at a fixed
     zoom, so very different ranges may look blurry or too coarse.

5.11 Stratford to Shenfield trains  (search for:  trainStop )
     Live arrivals come from TfL's Elizabeth line data for one station.
         trainStop:"910GSTFD"       TfL id of the station to watch (Stratford)
         trainDest:/shenfield/i     only trains whose destination matches
         trainCount:5               how many trains to list
     To watch another station or destination, change these (find a station id
     with https://api.tfl.gov.uk/StopPoint/Search?query=NAME&modes=elizabeth-line
     and use the id beginning 910G), and edit the panel title "STRATFORD >
     SHENFIELD" and the "via Romford" text in the trains() function. If the
     id gives no result the dashboard searches TfL for a Stratford station id
     automatically. Only trains whose destination is Shenfield are shown; a
     train ending at Gidea Park or Romford is not listed unless you change
     trainDest (for example /shenfield|gidea|romford/i). Times refresh every
     30 seconds.

5.12 Timings  (search for:  intervals: )
     C.intervals sets how often each feed refreshes, in milliseconds:
         weather 900000 (15 min)  tfl 120000 (2 min)  departures 30000
         trains 30000             radar 300000 (5 min)
     C.retryMs (default 60000) is how soon a failed train check is retried.
     C.cacheMs is how long (in milliseconds) saved data may be shown when a
     service is down (default 3600000 = one hour).

5.13 (no longer used)
     The speed and ping tests were removed in V28.

5.14 Screen size and layout  (search for:  --u: )
     The dashboard scales itself to the screen. All sizes in the style sheet
     are multiples of one fluid unit called --u. In landscape it is the
     smaller of (screen width / 1280) and (screen height / 800), so a
     1280 x 800 screen gives 1 pixel, a 1920 x 1200 screen gives 1.5 pixels,
     and so on. In portrait the reference size is 800 x 1280. To make
     everything bigger or smaller, change the 1280 and 800 numbers in the
     --u lines (smaller numbers = bigger text). The .55px value is the
     smallest allowed scale.
     Layout:  landscape shows the four panes in a 2 x 2 grid; portrait stacks
     them in one column.
     Scrolling:  if text does not fit (for example a larger font set in
     Fully Kiosk, or several lines with long delay descriptions), the Tube,
     Loughton and Stratford > Shenfield panes scroll with a finger swipe. The
     pane title stays put, a fade at the bottom edge shows there is more
     below, and each pane returns to the top 60 seconds after it was last
     touched (C.scrollResetMs, search for:  scrollResetMs ). The rain radar
     pane does not scroll.
     Not scaled: the text drawn on the rain radar map (range ring labels and
     credit line) keeps a fixed size.

5.15 Version label
     When you change the dashboard, update the "dashboard-version" meta tag,
     the <title> and the small version label near the bottom of the page. The
     cachePrefix value stores saved data in the browser. Change it if you want
     to clear all cached data.


-------------------------------------------------------------------------------
6. LIMITATIONS
-------------------------------------------------------------------------------

  - Train times: only Shenfield-bound Elizabeth line trains are shown, and
    TfL occasionally has no prediction for a train that is a long way off.
  - Free services change. For example, a free map provider recently began
    watermarking its free tiles. If a panel breaks, the status panel and the
    browser's developer console (F12 on a computer) will show which service
    stopped working.
  - Rain radar: the free service limits zoom, so the radar is slightly soft.


-------------------------------------------------------------------------------
7. TESTING ON A COMPUTER
-------------------------------------------------------------------------------

Open index.html in a desktop browser and press F12 for the Console. Resize the
window to roughly landscape tablet proportions (for example 1280 x 800). Errors
from failed feeds appear in red in the Console.


-------------------------------------------------------------------------------
8. CREDITS AND LICENCES
-------------------------------------------------------------------------------

  - Weather data: Open-Meteo.com (CC BY 4.0)
  - Transport data: Powered by TfL Open Data
  - Radar: RainViewer
  - Map: Esri, HERE, Garmin, OpenStreetMap contributors
  - Train times: Transport for London open data (Powered by TfL Open Data)

Add your own LICENSE file to the repository to say how others may reuse the
code.
