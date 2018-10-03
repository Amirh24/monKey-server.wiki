The following is a simple documentation for the monKey API:

monKey image endpoint:

http://bananomonkeys.herokuapp.com/image?address=<BANANO_WALLET_ADDRESS> 

the image endpoint takes 3 parameters:

* address - the wallet address from which the monkey image will be created.
* acc - in case you wish to see the monkey without any accessories, you can add acc=n. By default, accessories is on.
* bg - in case you wish to see the monkey with a fitting background color, you can add bg=t. By default, background is turned off
* format - in case you wish to get the monkey image in a png format, you can add format=png. By default, format=svg.

The address parameter is mandatory, the rest is not as they have default values.

Example:
Monkey image with default values:

http://bananomonkeys.herokuapp.com/image?address=ban_1kbqdm6i9x1cmfzskz9xofm53484n6zxsgp34opo4wtw3i8hz3d8hqwto14j

![Default values ](http://bananomonkeys.herokuapp.com/image?address=ban_1kbqdm6i9x1cmfzskz9xofm53484n6zxsgp34opo4wtw3i8hz3d8hqwto14j)

The same monkey image without accessories, with background and in a png format:

http://bananomonkeys.herokuapp.com/image?address=ban_1kbqdm6i9x1cmfzskz9xofm53484n6zxsgp34opo4wtw3i8hz3d8hqwto14j&bg=t&acc=n&format=png

![](http://bananomonkeys.herokuapp.com/image?address=ban_1kbqdm6i9x1cmfzskz9xofm53484n6zxsgp34opo4wtw3i8hz3d8hqwto14j&bg=t&acc=n&format=png)



monKey data endpoint:

api.monkeygen.com/<BANANO_WALLET_ADDRESS> 

Example:
http://api.monkeygen.com/ban_1kbqdm6i9x1cmfzskz9xofm53484n6zxsgp34opo4wtw3i8hz3d8hqwto14j results in:

{
  "accessories": {
    "glasses": [],
    "hat": [
      {
        "type": "BANDANA",
        "value": "Basic"
      }
    ],
    "misc": [
      {
        "type": "ONE_BANANA",
        "value": "Basic"
      }
    ],
    "mouth": [
      {
        "type": "BIG_TEETH_SMILE",
        "value": "Basic"
      }
    ],
    "shirt_and_pants": [
      {
        "type": "CLEAN_WHITE_T",
        "value": "Basic"
      }
    ],
    "shoes": [
      {
        "type": "BLUE_SHOES",
        "value": "Basic"
      }
    ],
    "tail": []
  },
  "address": "ban_1kbqdm6i9x1cmfzskz9xofm53484n6zxsgp34opo4wtw3i8hz3d8hqwto14j",
  "eye_color": [
    6,
    6,
    174,
    255
  ],
  "eye_color_in_hex": "#0606ae",
  "fur_color": [
    102,
    133,
    255,
    255
  ],
  "fur_color_in_hex": "#6685ff",
  "status": "Citizen"
}