This technical documentation is intended for content partners to standardize the delivery of catalog and availability information into the **Data Hub**.

## Delivery Infrastructure & Formats

To streamline the ingestion process, we offer technical flexibility regarding data reception:

* **Supported Formats:** `JSON`, `CSV`, and `XML`(Others Contact us).
* **Delivery Method:** We provide a dedicated **Amazon S3** environment for file uploads.
* **Access & Security:** We can adapt to various security schemas and access types, including IAM Roles, Bucket Policies, or specific Access Keys.

## Streaming Availability

### Data Schema Definition

#### Mandatory Variables
These fields are strictly required for the content to be correctly processed and indexed.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Id` | String | Unique identifier of the content within the partner's platform. |
| `Deeplinks` | Object/String | Direct links to the content for Web, iOS, Android, or CTV. |
| `Title` | String | Official title of the work. |
| `Type` | String | Content category: `movie`, `series`, or `episode`. |
| `Year` | Integer | Original release year. |
| `Directors` | Array/String | Director(s) of the content. |
| `Cast` | Array/String | Main cast or lead actors. |
| `Packages` | Array/String | Subscription plans where the content is available (e.g., "SVOD", "TVOD", "AVOD"). |

#### Complementary Variables
Additional fields that improve SEO, discovery, and recommendation accuracy.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Genres` | Array/String | Associated genres (e.g., Drama, Comedy, Thriller). |
| `Synopsis` | String | Detailed plot summary or description. |
| `IsOriginal` | Boolean | Defines if the content is an original production of the platform (`true`/`false`). |

#### Episode-Specific Variables
If the `Type` field is set to `episode`, the following fields become **mandatory**:

| Field | Type | Description |
| :--- | :--- | :--- |
| `EpisodeNumber` | Integer | The episode number within the season. |
| `SeasonNumber` | Integer | The season number to which the episode belongs. |

### Format Examples

#### JSON (Recommended)
```json
{
  "Id": "content-998877",
  "Title": "The Great Return",
  "Type": "movie",
  "Year": 2025,
  "Deeplinks": "https://platform.com/watch/998877",
  "Directors": ["Lucía Fernández"],
  "Cast": ["Carlos Ruiz", "Elena Guerin"],
  "Packages": ["SVOD"],
  "Genres": ["Action", "Adventure"],
  "Synopsis": "A veteran explorer must return to the jungle...",
  "IsOriginal": true
}
```
#### CSV or TSV
```csv
Id,Title,Type,Year,Deeplinks,Directors,Cast,Packages,IsOriginal
"content-998877","The Great Return","movie",2025,"https://platform.com/watch/998877","Lucía Fernández","Carlos Ruiz, Elena Guerin","SVOD",true
```

#### XML
```xml
<Content>
    <Id>content-998877</Id>
    <Title>The Great Return</Title>
    <Type>movie</Type>
    <Year>2025</Year>
    <Deeplinks>
        <Link>https://platform.com/watch/998877</Link>
    </Deeplinks>
    <Directors>Lucía Fernández</Directors>
    <Cast>Carlos Ruiz, Elena Guerin</Cast>
    <Packages>SVOD</Packages>
    <IsOriginal>true</IsOriginal>
</Content>
```

## Livestreaming
### Data Schema Definition
#### 1. Channels
These fields define the linear channel or livestream source.

Field | Type | Description
-- | -- | --
Id | String | Unique identifier of the channel.
Name | String | The public name of the channel.
Deeplinks | Object/String | Direct links to play the channel stream.
Genre | Array/String | Channel category (e.g., News, Sports, Kids).
BusinessModel | String | Monetization model (e.g., FAST, PayTV, Free).
IsFast | Boolean | Indicates if the channel is a FAST channel (true/false).
FastBy | String | Classification logic if FAST: Content (Single IP) or Genre (Thematic).

#### 2. Contents 
Metadata regarding the specific program, movie, or episode airing on the stream.

Field | Type | Description
-- | -- | --
Id | String | Unique identifier of the content asset.
Title | String | Title of the program or movie.
Type | String | Content category: movie, series, episode or live_event.
Year | Integer | Original release year.
Directors | Array/String | Director(s) of the content.
Cast | Array/String | Main cast or stars.
Deeplinks | Object/String | (Optional) Specific link to the content (VOD) if available.
Synopsis | String | Plot summary.
Duration | Integer | Runtime of the content asset in seconds/minutes.

##### Conditional Fields `(If Type is episode)`:

Field | Type | Description
-- | -- | --
EpisodeNumber | Integer | The episode number.
SeasonNumber | Integer | The season number.

#### 3. Schedule / Events
The mapping table that places Content onto a Channel at a specific time.

Field | Type | Description
-- | -- | --
Id | String | Unique identifier for the schedule slot/event.
ChannelId | String | Reference to the Channel Id.
ContentId | String | Reference to the Content Id.
StartDate | DateTime | ISO 8601 Start time (e.g., 2025-10-20T20:00:00Z).
EndDate | DateTime | ISO 8601 End time.
Duration | Integer | Duration of the slot (may differ from asset duration due to ads).
Deeplink | String | (Optional) Specific deep link for this live event time slot.

### Format Examples
#### JSON (Recommended - EPG Style)
Note: This example shows a nested structure often used for EPG ingestion.

```json
{
  "Channel": {
    "Id": "ch-101",
    "Name": "Action 24/7",
    "Deeplinks": "https://platform.com/live/ch-101",
    "Genre": "Action",
    "BusinessModel": "FAST",
    "IsFast": true,
    "FastBy": "Genre"
  },
  "Schedule": [
    {
      "Id": "evt-20251020-01",
      "StartDate": "2025-10-20T20:00:00Z",
      "EndDate": "2025-10-20T22:00:00Z",
      "Duration": 7200,
      "Content": {
        "Id": "mv-5566",
        "Title": "Sky High Adventure",
        "Type": "movie",
        "Year": 2024,
        "Directors": ["John Smith"],
        "Cast": ["Jane Doe", "Mark Twain"],
        "Synopsis": "A pilot attempts to break the sound barrier...",
        "Duration": 7000
      }
    }
  ]
}
```

#### CSV or TSV (Flat Structure - Schedule Focus)
Note: For CSV, data is often flattened so each row represents a Schedule Slot with Channel and Content info included.

```csv
ScheduleId,ChannelId,ChannelName,IsFast,FastBy,StartDate,EndDate,ContentId,ContentTitle,ContentType,Season,Episode
"evt-01","ch-101","Action 24/7",true,"Genre","2025-10-20T20:00:00Z","2025-10-20T22:00:00Z","mv-5566","Sky High Adventure","movie",,
"evt-02","ch-101","Action 24/7",true,"Genre","2025-10-20T22:00:00Z","2025-10-20T23:00:00Z","ep-9988","Cop Show","episode",2,5
```

#### XML

```xml
<Livestreaming>
    <Channel>
        <Id>ch-101</Id>
        <Name>Action 24/7</Name>
        <Deeplinks>https://platform.com/live/ch-101</Deeplinks>
        <BusinessModel>FAST</BusinessModel>
        <IsFast>true</IsFast>
        <FastBy>Genre</FastBy>
    </Channel>
    <Schedule>
        <Event>
            <Id>evt-20251020-01</Id>
            <StartDate>2025-10-20T20:00:00Z</StartDate>
            <EndDate>2025-10-20T22:00:00Z</EndDate>
            <Content>
                <Id>mv-5566</Id>
                <Title>Sky High Adventure</Title>
                <Type>movie</Type>
                <Year>2024</Year>
            </Content>
        </Event>
    </Schedule>
</Livestreaming>
```
