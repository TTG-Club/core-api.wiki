# Пример JSON'а детальника вида
```json
{
  "url": "aasimar",
  "description": "Aasimar are mortals with celestial heritage. They have traits hinting at their divine ancestry, like glowing eyes or metallic freckles.",
  "gallery": [
    "https://img.ttg.club/races/Aasimar.webp",
    "https://i.pinimg.com/originals/2c/4e/ed/2c4eed0d3017600ae4cd05babbada000.png",
    "https://www.worldanvil.com/uploads/images/1e9bea922bdf306b2b6857d9fee6208c.png"
  ],
  "updatedAt": "2024-11-07T20:10:00Z",
  "parent": {
    "name": {
      "rus": "Aasimar",
      "eng": "Aasimar"
    },
    "url": "aasimar"
  },
  "subspecies": [
    {
      "name": {
        "rus": "Aasimar",
        "eng": "Aasimar"
      },
      "url": "aasimar"
    }
  ],
  "features": [
    {
      "url": "aasimar/light-bearer",
      "description": "This feature allows the aasimar to use the Light cantrip at will.",
      "updatedAt": "2024-11-07T20:10:00Z",
      "image": "aasimar/picture",
      "name": {
        "rus": "Light Bearer",
        "eng": "Light Bearer",
        "alt": "Light Carrier"
      },
      "source": {
        "name": {
          "rus": "ПХБ",
          "eng": "PHB",
          "short": "PHB"
        },
        "group": {
          "rus": "Официальные источники",
          "short": "Basic"
        },
        "page": 156,
        "homebrew": false,
        "thirdParty": false
      },
      "tags": [
        {
          "name": "magic",
          "value": "aasimar"
        },
        {
          "name": "raciua",
          "value": "aasimar"
        },
        {
          "name": "light",
          "value": "aasimar"
        }
      ]
    }
  ],
  "group": {
    "rus": "Происхождение",
    "eng": "Basic",
    "short": "Basic"
  },
  "image": "https:/ttg.club/aasimar/picture",
  "name": {
    "rus": "Aasimar",
    "eng": "Aasimar",
    "alt": "Angel-blooded"
  },
  "source": {
    "name": {
      "rus": "ПХБ",
      "eng": "PHB",
      "short": "PHB"
    },
    "group": {
      "rus": "Официальные источники",
      "short": "Basic"
    },
    "page": 155,
    "homebrew": false,
    "thirdParty": false
  },
  "properties": {
    "size": "Средний",
    "type": "Гуманоид",
    "darkVision": 60,
    "speed": {
      "base": 30,
      "fly": 0,
      "climb": 0,
      "swim": 0
    }
  }
}
```
# Создание вида
```json
{
  "url": "aasimar-fallen",
  "name": {
    "rus": "Аасимар (павший)",
    "eng": "Aasimar (fallen)",
    "alt": "упавший пропащий приземливщийся Больше не летающий ангел"
  },
  "description": "Aasimar are mortals with celestial heritage. They have traits hinting at their divine ancestry, like glowing eyes or metallic freckles.",
  "image": "https:/ttg.club/aasimar/picture.webp",
  "gallery": [
    "https://img.ttg.club/races/Aasimar.webp",
    "https://i.pinimg.com/originals/2c/4e/ed/2c4eed0d3017600ae4cd05babbada000.png",
    "https://www.worldanvil.com/uploads/images/1e9bea922bdf306b2b6857d9fee6208c.png"
  ],
  "parent": "aasimar", // url of parent
  "source": {
    "name": "PHB", // url from /api/v2/sources/search
    "page": 155
  },
  "properties": {
    "size": "Средний", // key (like enum) from /api/v2/directory/sizes
    "type": "Гуманоид", // key (like enum) from /api/v2/directory/creature/types
    "darkVision": 60,
    "speed": {
      "base": 30,
      "fly": 0,
      "climb": 0,
      "swim": 0
    }
  },
  "features": ["light-bearer", "dark-vision", "languages"], // Array<"url"> from /api/v2/features/search
  "tags": ["упавший", "пропащий", "приземливщийся"]
}
```
