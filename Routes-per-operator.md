The data for the routes per operator is structured as follows:

```
operator {
  lineCode {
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
| lineCode  | String  | The code for the specific line as given by the operator|
| transportType | String  | The type of the vehicle (tram/bus/metro/train)  |
| stops | Array  | All the stops the vehicle picks up passengers  |
| stopCode | Integer  | The stop's identifier  |
| orderNumber | Integer  | Indicates which stop this is in the line's route  |

