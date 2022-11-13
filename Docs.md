### Api Endpoints
- /asssets/risks (GET)
- /assets/returnRates (GET)
- /assets/reccomend (GET)
- /userProfile (POST)
```
var newUserProfile = {

        "username": req.body.username,
        "publicStockPercent": parseFloat(req.body.publicStockPercent),
        "privateStockPercent": parseFloat(req.body.privateStockPercent),
        "bondsPercent": parseFloat(req.body.bondsPercent),
        "cryptoPercent": parseFloat(req.body.cryptoPercent),
        "forexPercent": parseFloat(req.body.forexPercent),
        "liquidityPrefrence": req.body.liquidityPrefrence,
        "investmentLength": parseInt(req.body.investmentLength),
        "disposableIncomeBracket": req.body.disposableIncomeBracket,
        "financialGoal": req.body.financialGoal

    };
```