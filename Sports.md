## sports
We are moving forward in our live sporting events project. We are currently adapting our schemas to align with [schema.org](https://schema.org) standards, ensuring easy integration for clients. Focusing on major sports and leagues, we plan to release the initial version of the schema in `May 2024`. We will make every effort to ensure that this version will also include additional data, such as lineups and detailed information about teams and players.

| Field                 | Type     | Description | Example |
|-----------------------|----------|-------------|---------|
| `@context`            | String   | The schema that defines the data context, typically a URL pointing to a definition like Schema.org. | http://schema.org |
| `@type`               | String   | The type of this entity, here it is a `BroadcastEvent`. | BroadcastEvent |
| `event_id`            | String   | Unique event HashId |5e54254cbc74b8562a16619622d3be41333383e128d72c7a24dab9e9a3e57db0 |
| `isLiveBroadcast`     | Boolean  | Indicates if the event is a live broadcast. | `false` `true` |
| `eventAttendanceMode` | String   | Mode of attendance, here specified as `OnlineEventAttendanceMode` indicating an online event. | OnlineEventAttendanceMode |
| `broadcastOfEvent`    | Object   | An embedded object that describes the sports event being broadcast. Details follow in nested dictionary. | [View More In broadcastOfEvent](#nested-within-broadcastofevent) |

### Nested within broadcastOfEvent
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `@type` | String | Specifies the type | SportsEvent |
| `sport` | String | The type of sport. | Baseball |
| `organizer` | Object | Object detailing the organizer. | [View More In organizer](#nested-within-organizer) |
| `eventStatus` | String | The status of the event. | EventScheduled |
| `name` | String | Name of the sports event, same as the broadcast event. | Seattle Mariners vs. Texas Rangers |
| `description` | String | Description of the sports event, same as the broadcast event. | Seattle Mariners vs. Texas Rangers MLB 2024 |
| `awayTeam` | Object | Details about the away team, specified further in nested dictionary. | [View More In awayTeam](#nested-within-awayteam-and-hometeam) |
| `homeTeam` | Object | Details about the home team, specified further in nested dictionary. | [View More In awayTeam](#nested-within-awayteam-and-hometeam) |
| `startDate` | DateTime | Start date and time for the sports event, matches the broadcast event. | 2024-04-24T00:05:00Z |
| `location` | Object | The location of the event, described further in nested dictionary. | [View More In location](#nested-within-location) |
| `offers` | Object | Offers related to the event, including pricing and URLs, described further in nested dictionary. | [View More In offers](#nested-within-offers) |
| `audience` | Object | The intended audience for the event. | Sports Fans |
