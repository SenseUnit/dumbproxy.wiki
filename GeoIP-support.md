dumbproxy supports loading and querying Maxmind GeoIP databases from JS scripts. Here's an example of proxy router script which makes decision on next upstream proxy based on country of connection destination address:

```js
const mmdb = mmdbOpen("/home/user/src/test/GeoLite2-City.mmdb");

function getProxy(req, dst, username) {
  if (dst.preview) {
    // It's a first invocation of proxy router for this connection,
    // without the resolved host address to determine if next proxy 
    // needs the address resolved in advance.
    // We do want it to be resolved because we decide upstream on
    // destination IP address.
    return "force-resolve://";
  }

  // Destination IP address should be in dst.resolvedHost unless
  // the request was a literal IP dial and no name resolving ever took place.
  const ip = dst.resolvedHost !== null ? dst.resolvedHost : dst.originalHost;
  try {
    switch (mmdb.lookup(ip).country.iso_code) {
      case "UA":
        return ""; // direct connection
      default:
        return "http://127.0.0.1:18080";
    }
  } catch (err) {
    print(`MMDB lookup error: ${err}`);
    return "http://127.0.0.1:18080"; // some fallback proxy here
  }
}
```

Typical object returned by query to GeoLite City database looks like this:

```json
{
  "city": {
    "geoname_id": 4744870,
    "names": {
      "fr": "Ashburn",
      "ja": "アッシュバーン",
      "pt-BR": "Ashburn",
      "ru": "Ашберн",
      "zh-CN": "阿什本",
      "de": "Ashburn",
      "en": "Ashburn",
      "es": "Ashburn"
    }
  },
  "continent": {
    "code": "NA",
    "geoname_id": 6255149,
    "names": {
      "en": "North America",
      "es": "Norteamérica",
      "fr": "Amérique du Nord",
      "ja": "北アメリカ",
      "pt-BR": "América do Norte",
      "ru": "Северная Америка",
      "zh-CN": "北美洲",
      "de": "Nordamerika"
    }
  },
  "country": {
    "geoname_id": 6252001,
    "iso_code": "US",
    "names": {
      "fr": "États-Unis",
      "ja": "アメリカ",
      "pt-BR": "EUA",
      "ru": "США",
      "zh-CN": "美国",
      "de": "USA",
      "en": "United States",
      "es": "Estados Unidos"
    }
  },
  "location": {
    "accuracy_radius": 20,
    "latitude": 39.0469,
    "longitude": -77.4903,
    "metro_code": 511,
    "time_zone": "America/New_York"
  },
  "postal": {
    "code": "20149"
  },
  "registered_country": {
    "names": {
      "zh-CN": "阿联酋",
      "de": "Vereinigte Arabische Emirate",
      "en": "United Arab Emirates",
      "es": "Emiratos Árabes Unidos",
      "fr": "Émirats Arabes Unis",
      "ja": "アラブ首長国連邦",
      "pt-BR": "Emirados Árabes Unidos",
      "ru": "ОАЭ"
    },
    "geoname_id": 290557,
    "iso_code": "AE"
  },
  "subdivisions": [
    {
      "geoname_id": 6254928,
      "iso_code": "VA",
      "names": {
        "zh-CN": "弗吉尼亚州",
        "de": "Virginia",
        "en": "Virginia",
        "es": "Virginia",
        "fr": "Virginie",
        "ja": "バージニア州",
        "pt-BR": "Virgínia",
        "ru": "Вирджиния"
      }
    }
  ]
}
```

Presence of individual fields may vary for different kinds of GeoIP databases and available information on queried IP.