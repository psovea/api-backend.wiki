
The data for the routes per operator is structured in a JSON object as follows and send to the static (aws) database.

```
operator {
  lineIdentifier {
    lineCode
    lineName,
    destinationName,
    direction,
    lineNumberName,
    transportType,
    totalStops,
    stops : [{
       stopCode,
       orderNumber
    }]
  }
}
```

| Name  | Type  | Description  |
|---|---|---|
| operator  | String  | The name of the operator (such as GVB) |
| lineIdentifier | String | The linecode/direction to separate two directions in one line|
| lineCode  | String  | The code for the specific line as given by the operator|
| lineName | String | The full name of the line (f.e. Muiderpoort - Amstelstation) | 
| destinationName | String | The final destination of the line (f.e. Muiderpoort) |
| direction| Int | The direction is given in 1 or 2 for outward or inward journey |
| transportType | String  | The type of the vehicle (tram/bus/metro/train)  |
| stops | Array  | All the stops the vehicle picks up passengers  |
| stopCode | Integer  | The stop's identifier  |
| orderNumber | Integer  | Indicates which stop this is in the line's route  |

