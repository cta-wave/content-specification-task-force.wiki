**_"Video Profile for Dolby Vision Dynamic Metadata"_**

## For a Provisional media profile:
### Name/company of designated proponent
Brian Link / Dolby Laboratories (brian.link@dolby.com)

Note: The Designated proponent is responsible for providing all deliverables necessary to meet the WAVE Media Profile requirements.

### Market relevance
Meet at least one of the following conditions.
#### Codec with existing market relevance 
 1. Digital Media Service Providers (at least 3): 
    1. Amazon Video
    2. Netflix
    3. Vudu
    4. iTunes
 2. Digital Media Playback Devices available in the market (at least 5): 
    1. LG OLED Televisions
    2. Vizio P-Series Televisions
    3. Sony OLED Bravia Televisions
    4. LG G6 smart phone
    5. TCL Roku Televisions
    6. Google Chromecast
    7. Apple TV, iPhone 8, iPhone X


### Open standards
List the standard for the media profile:  
* Information technology — Coding of audio-visual objects — Part 19: Common media application format (CMAF) for segmented media, Amendment 2: xHE-AAC and other media profiles
* SMPTE ST 2094-10:2016, “Dynamic Metadata for Color Volume Transform – Application #1”
* DASH-IF Interoperability Points v4.1
* ETSI GS CCM 001 “Compound Content Management”
* SMPTE ST 2084:2014: “High Dynamic Range Electro-Optical Transfer Function of Mastering Reference Displays”
* Recommendation ITU-R BT.2100: “Image parameter values for high dynamic range television for use in production and international programme exchange”
* ATSC Candidate Standard: A/341 Amendment – 2094-10

Note:  To meet the WAVE Media Profile ‘open standard’ requirement, the media profile in question must have been developed following an open specification process which supports independent implementations, or is in the process of being published under such a process. 

_Dolby Vision specification in WAVE: The Dolby Vision profile will be specified as a CMAF Supplemental Data per the MPEG CMAF Amendment 2 specification._

_Binding Language (to be inserted into the WAVE Content Specification):_ 
> Dolby Vision: Content that contains Dolby Vision metadata shall include the compatibility file brand (‘cdv1’) in addition to the file brand of the underlying WAVE video profile (for example, HDR10 ‘chd1’), see [MPEG CMAF AMendment 2] Sections 6.5.5.4 and 6.5.5.6.  This identifies the content as including the Dolby Vision dynamic metadata in the SEI messages, as specified below. 

> All requirements on the underlying video stream remain in place (see Sections TBD), including requirements for conformance with BT.2020 and BT.2084.  

> The video streams shall include SEI messages as specified in Recommendation ITU-T T.35[IT35] SEI message and contains the message DM_data() (named display management SEI Message), as defined in DASH-IF Interoperability Points v4.1 Annex E “Display Management Message”.

>Note: The underlying media profile is unchanged, and all requirements continue to apply on the underlying video profile, as described in the CMAF specification. Table XX identifies the possible combinations of Dolby Vision and the underlying layer. Currently the table includes a single row, as only currently supported underlying WAVE video profile is HDR10 (‘chd1’).

Table 1 - Dolby Vision CMAF Supplemental Data
| Supplemental | Format  |        Notes       | Target CMAF | File   |
| Data         |         |                    | Tracks      | Brand  |
|--------------|---------|--------------------|-------------|--------|
| Dolby Vision | DM_data | SMPTE 2094-10      | HDR 10      | 'cdv1' |
|              |         | metadata contained | 'chd1'      |        |
|              |         | in SEI messages    |             |        |

### Normative references
List the normative reference of the media profile: 
* SMPTE ST 2086:2014, “Mastering Display Color Volume Metadata Supporting High Luminance And Wide Color Gamut Images”
* SMPTE ST 2094-1:2016, “Dynamic Metadata for Color Volume Transform – Core Components”
* SMPTE ST 2094-10:2016, “Dynamic Metadata for Color Volume Transform – Application #1”
* DASH-IF Interoperability Points v4.1
* ETSI GS CCM 001 “Compound Content Management”
* SMPTE ST 2084:2014: “High Dynamic Range Electro-Optical Transfer Function of Mastering Reference Displays”
* Recommendation ITU-R BT.2100: “Image parameter values for high dynamic range television for use in production and international programme exchange”
* Recommendation ITU-R BT.1886: “Reference electro-optical transfer function for flat panel displays used in HDTV studio production”
* ATSC Candidate Standard: A/341 Amendment – 2094-10 (currently Proposed Standard, approx Final 12/31/2017)

Note: To meet the WAVE Media Profile ‘normative referenceable’ requirement, the organization where the media profile has been or will be published must meet the CTA normative reference policy and be at a level of technical maturity where only editorial changes are possible.

### Test and conformance tools
Please provide a timeline for test content and conformance tools.
#### Test Content
Timeline: Test Content is available for other Dolby Vision OTT implementations. The WAVE-specific test content timeline is TBD.

#### Conformance Tools
Timeline: Conformance tools are available for other Dolby Vision OTT implementations, the WAVE-specific conformance tools timeline is TBD.

Note 1: To become an approved WAVE Media Profile the test and conformance tools for content verification as well as test vectors for device verification must be available to WAVE.
 
Note 2: Media Profiles included in this specification for which no test and conformance material is provided are only published as Provisional WAVE Media Profiles and may be removed if no test and conformance material is provided before releasing a new version of this specification. 

## For an Approved media profile:
### WAVE compatibility
1. Does the media profile specification include its ISOBMFF encapsulation? (Y/N): Y

   1.1. If the case of Y, which organization/spec? TBD (ISO/IEC 23000-19 for SEI messages)

   1.2. In the case of N, 

       Do you have a preliminary draft to be included in a WAVE spec? (Y/N):

       When will the complete media profile specification be published by external org? DATE

2. Have you tested the media profiles with W3C MSE? (Y/N): Y

3. Any reported incompatibilities with W3C MSE? (Y/N): N