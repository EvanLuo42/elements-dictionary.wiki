## Usage

To use this dictionary, you need to download the zip file in the release page. After you downloaded it, extract it under your dictionary folder which can be reached by `File->Open Dictionaries Folder` in Dictionary app. Then you can select `Elements Dictionary` in `Settings` and use it.

## Contribute

If you want to edit the dictionary, just modify on the `dict.json` like below.

```json
{
    "symbol": "H",
    "name": "Hydrogen",
    "details": {
      "Atomic Number": 1,
      "Relative Atomic Mass": "1.01",
      "Electron Configuration": "1s<sup>1</sup>",
      "Melting Point": "-259.2 °C",
      "Group": 1,
      "Period": 1,
      "Atomic Radius": "53 pm",
      "Electronegativity": "2.20"
    }
},
```

Also, if you want to add more field, you can still modify it in `dict.json` like below.

```json
{
    "symbol": "H",
    "name": "Hydrogen",
    "details": {
      "Atomic Number": 1,
      "Relative Atomic Mass": "1.01",
      "Electron Configuration": "1s<sup>1</sup>",
      "Melting Point": "-259.2 °C",
      "Group": 1,
      "Period": 1,
      "Atomic Radius": "53 pm",
      "Electronegativity": "2.20"
      "Some New Field": "Something..."
    }
},
```

## Build

To build dictionary, you need to first execute:

`pip3 install -r requirements.txt`

And move to `Elements Dictionary/Elements Dictionary` by:

`cd "Elements Dictionary/Elements/Dictionary"`

Execute:

`make && make install`

In this step, if you have any requirement that is not on your computer, see [this](https://github.com/ilius/pyglossary/blob/master/doc/apple.md).

Then, you can open Apple Dictionary to add Elements Dictionary.