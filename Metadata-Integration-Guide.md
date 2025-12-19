This technical documentation is intended for content partners to standardize the delivery of catalog and availability information into the **Data Hub**.

---

## 1. Delivery Infrastructure & Formats

To streamline the ingestion process, we offer technical flexibility regarding data reception:

* **Supported Formats:** `JSON`, `CSV`, and `XML`.
* **Delivery Method:** We provide a dedicated **Amazon S3** environment for file uploads.
* **Access & Security:** We can adapt to various security schemas and access types, including IAM Roles, Bucket Policies, or specific Access Keys.

## Streaming Availability
---

## 2. Data Schema Definition

### 2.1 Mandatory Variables
These fields are strictly required for the content to be correctly processed and indexed.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Id` | String | Unique identifier of the content within the partner's platform. |
| `Deeplinks` | Array/URL | Direct links to the content for Web, iOS, Android, or CTV. |
| `Title` | String | Official title of the work. |
| `Type` | String | Content category: `movie`, `series`, or `episode`. |
| `Year` | Integer | Original release year. |
| `Directors` | Array/String | Director(s) of the content. |
| `Cast` | Array/String | Main cast or lead actors. |
| `Packages` | Array/String | Subscription plans where the content is available (e.g., "Basic", "Premium"). |

### 2.2 Complementary Variables
Additional fields that improve SEO, discovery, and recommendation accuracy.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Genres` | Array/String | Associated genres (e.g., Drama, Comedy, Thriller). |
| `Synopsis` | String | Detailed plot summary or description. |
| `IsOriginal` | Boolean | Defines if the content is an original production of the platform (`true`/`false`). |

### 2.3 Episode-Specific Variables
If the `Type` field is set to `episode`, the following fields become **mandatory**:

| Field | Type | Description |
| :--- | :--- | :--- |
| `EpisodeNumber` | Integer | The episode number within the season. |
| `SeasonNumber` | Integer | The season number to which the episode belongs. |

---

## 3. Format Examples

### JSON (Recommended)
```json
{
  "Id": "content-998877",
  "Title": "The Great Return",
  "Type": "movie",
  "Year": 2025,
  "Deeplinks": ["[https://platform.com/watch/998877](https://platform.com/watch/998877)"],
  "Directors": ["Lucía Fernández"],
  "Cast": ["Carlos Ruiz", "Elena Guerin"],
  "Packages": ["Premium"],
  "Genres": ["Action", "Adventure"],
  "Synopsis": "A veteran explorer must return to the jungle...",
  "IsOriginal": true
}
```

```csv
Id,Title,Type,Year,Deeplinks,Directors,Cast,Packages,IsOriginal
"content-998877","The Great Return","movie",2025,"[https://platform.com/watch/998877](https://platform.com/watch/998877)","Lucía Fernández","Carlos Ruiz, Elena Guerin","Premium",true
```

```xml
<Content>
    <Id>content-998877</Id>
    <Title>The Great Return</Title>
    <Type>movie</Type>
    <Year>2025</Year>
    <Deeplinks>
        <Link>[https://platform.com/watch/998877](https://platform.com/watch/998877)</Link>
    </Deeplinks>
    <Directors>Lucía Fernández</Directors>
    <Cast>Carlos Ruiz, Elena Guerin</Cast>
    <Packages>Premium</Packages>
    <IsOriginal>true</IsOriginal>
</Content>
```