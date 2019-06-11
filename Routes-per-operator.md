The data for the routes per operator is structured as follows:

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
| lineIdentifier | String | The linecode and direction to separate two directions in one line|
| lineCode  | String  | The code for the specific line as given by the operator|
| lineName | String | The name  | 
| destinationName | String |  |
| direction| Int | The direction is given in 1 or 2 for outward or inward journey |
| transportType | String  | The type of the vehicle (tram/bus/metro/train)  |
| stops | Array  | All the stops the vehicle picks up passengers  |
| stopCode | Integer  | The stop's identifier  |
| orderNumber | Integer  | Indicates which stop this is in the line's route  |

