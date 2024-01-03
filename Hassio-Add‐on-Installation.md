# NHL Goal Celebration with Home Assistant

In this guide, we will show you how to set up a fun NHL goal celebration in your Home Assistant setup. This celebration automation will trigger when your favorite NHL team scores a goal, creating a dynamic and immersive experience in your home.

## Prerequisites

Before you begin, ensure you have the following prerequisites in place:

- Home Assistant installed and configured.
- Access to the Home Assistant Supervisor dashboard.


## Setting up Goalfeed Hass.io Add-On

We will use the Goalfeed Hass.io Add-On to receive real-time NHL goal updates. Follow these steps to add the custom Goalfeed Hass.io repository and install the add-on:

1. Open the Home Assistant Supervisor dashboard.

2. Click on "Add-On Store" in the sidebar.

3. In the "Repositories" tab, click the "Add" button.

4. Enter the URL of the Goalfeed Hass.io Add-On repository: `https://github.com/goalfeed/hassio-goalfeed-repository`.

5. Click "Add" to add the repository.

6. In the "Add-On Store," search for "Goalfeed."

7. Click on the "Goalfeed" add-on.

8. Click the "Install" button.

9. Wait for the installation to complete.

## Configuration

Once the Goalfeed Hass.io Add-On is installed, you need to configure it to specify the NHL or MLB teams you want to receive goal alerts for. In the configuration tab of the add-on, specify the shortcode(s) for the teams you wish to get events for, then when you've done that, start the add-on. We also recommend setting the add-on to start when Home Assistant starts and enabling the watchdog.

## NHL and MLB Team Shortcodes

Determine the two or three character shortcode for the MLB and NHL team(s) you want to monitor. Here is a list of shortcodes for NHL and MLB teams:

### NHL Teams:

1. Anaheim Ducks: "ANA"
2. Arizona Coyotes: "ARI"
3. Boston Bruins: "BOS"
4. Buffalo Sabres: "BUF"
5. Calgary Flames: "CGY"
6. Carolina Hurricanes: "CAR"
7. Chicago Blackhawks: "CHI"
8. Colorado Avalanche: "COL"
9. Columbus Blue Jackets: "CBJ"
10. Dallas Stars: "DAL"
11. Detroit Red Wings: "DET"
12. Edmonton Oilers: "EDM"
13. Florida Panthers: "FLA"
14. Los Angeles Kings: "LAK"
15. Minnesota Wild: "MIN"
16. Montreal Canadiens: "MTL"
17. Nashville Predators: "NSH"
18. New Jersey Devils: "NJD"
19. New York Islanders: "NYI"
20. New York Rangers: "NYR"
21. Ottawa Senators: "OTT"
22. Philadelphia Flyers: "PHI"
23. Pittsburgh Penguins: "PIT"
24. San Jose Sharks: "SJS"
25. Seattle Kraken: "SEA"
26. St. Louis Blues: "STL"
27. Tampa Bay Lightning: "TBL"
28. Toronto Maple Leafs: "TOR"
29. Vancouver Canucks: "VAN"
30. Vegas Golden Knights: "VGK"
31. Washington Capitals: "WSH"
32. Winnipeg Jets: "WPG"

### MLB Teams:

1. Arizona Diamondbacks: "ARI"
2. Atlanta Braves: "ATL"
3. Baltimore Orioles: "BAL"
4. Boston Red Sox: "BOS"
5. Chicago White Sox: "CHW"
6. Chicago Cubs: "CHC"
7. Cincinnati Reds: "CIN"
8. Cleveland Guardians: "CLE"
9. Colorado Rockies: "COL"
10. Detroit Tigers: "DET"
11. Houston Astros: "HOU"
12. Kansas City Royals: "KCR"
13. Los Angeles Angels: "LAA"
14. Los Angeles Dodgers: "LAD"
15. Miami Marlins: "MIA"
16. Milwaukee Brewers: "MIL"
17. Minnesota Twins: "MIN"
18. New York Yankees: "NYY"
19. New York Mets: "NYM"
20. Oakland Athletics: "OAK"
21. Philadelphia Phillies: "PHI"
22. Pittsburgh Pirates: "PIT"
23. San Diego Padres: "SD"
24. San Francisco Giants: "SF"
25. Seattle Mariners: "SEA"
26. St. Louis Cardinals: "STL"
27. Tampa Bay Rays: "TB"
28. Texas Rangers: "TEX"
29. Toronto Blue Jays: "TOR"
30. Washington Nationals: "WSH"

## Done!

You should now be receiving 'goal' events in Home Assistant whenever your team scores. If you'd like to receive test goal events for the purposes of developing your automations. Check the test box in the configuration tab and restart the add-on and you'll receive a goal event every minute