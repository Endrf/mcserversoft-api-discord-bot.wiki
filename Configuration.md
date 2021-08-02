## Configuration
  ### Default:
  ```json
    "bot_token": "",
    "prefix": "-",
    "embedColor": "#5ef25e",
    "mcssURL": "http://127.0.0.1",
    "mcssPort": "25560",
    "mcssUsername": "admin",
    "mcssPassword": "password",
    "statusText": "MC Server Soft",
    "statusType": "WATCHING"
  ```
  
  ### Meanings:
  #### <code>bot_token</code> - The token for your discord bot. (Obtain through discord developer portal)
  #### <code>prefix</code> - The prefix you want the discord to respond to in your discord server.
  #### <code>embedColor</code> - The color you want on the side of embed messages.
  #### <code>mcssURL</code> - The URL for your MCSS API. If the discord bot is on the same computer as mcss use "127.0.0.1". If it's on the same network set it to the local ip address of the computer that mcss is running on. If it's on a different network you have to port forward and use your public ip address.
  #### <code>mcssPort</code> - The port mcss api is running on. (Found in mcss api settings and is usually 25560)
  #### <code>mcssUsername</code> - The username for the mcss api. (Found in mcss api settings)
  #### <code>mcssPassword</code> - The password for the mcss api. (Found in mcss api settings)
  #### <code>statusText</code> - The status that the discord bot displays.
  #### <code>statusType</code> - The type of status the discord bot displays. (PLAYING or WATCHING)