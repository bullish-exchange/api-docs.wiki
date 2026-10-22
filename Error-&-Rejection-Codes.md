   # FIX API

   ## Order OrdRejReason Map
   - The `OrdRejReason:103` is a field on a FIX execution report which provides details on the reasoning for the current state of the order.
   - The `Text:58` is the textual description which explains the `OrdRejReason`.
   - While the exact wording of the `Text:58` may change, `OrdRejReason` always refers to the same rejection reason in a general sense.
   - For instance, the `OrdRejReason` 2009 will always refer to an invalid market symbol.

   | OrdRejReason | Text |
   | ---------- |---------------- |
   | 1 | Unknown symbol |
   | 5 | Unknown order |
   | 6 |  Duplicate order |
   | 13 | Incorrect quantity |
   | 15 | Invalid account |
   | 18 | Invalid price |
   | 1001 | Ok |
   | 1002 | Unable to place request  |
   | 2001 | Bad incoming request |
   | 2002 | Invalid user's client id |
   | 2003 | Invalid handle |
   | 2004 | Invalid quantity |
   | 2005 | Unknown error  |
   | 2006 | Invalid account type, account must be spot |
   | 2007 | Account already exist  |
   | 2008 | Invalid side, side must me from buy or sell  |
   | 2009 | Invalid market |
   | 2010 | Account doesn't exist  |
   | 2011 | Account types are different  |
   | 2012 | Invalid price  |
   | 2013 | Invalid order type, type must be from limit, market, stop-limit  |
   | 2015 | Exceeded maximum amount of allowed open margin orders  |
   | 2016 | Unknown request type |
   | 2017 | Invalid order id |
   | 2018 | Unknown time in force option |
   | 2020 | Margin trading is not allowed  |
   | 2021 | Exceeded maximum amount of allowed open spot orders  |
   | 2029 | Invalid request id |
   | 2035 | Invalid nonce  |
   | 2115 | Invalid auction |
   | 2124 | Exchange halted |
   | 3001 | Account doesn't have sufficient balance  |
   | 3002 | Order is not found |
   | 3003 | Borrowing is unavailable |
   | 3004 | Unable to adjust balance |
   | 3005 | Insufficient balance |
   | 3006 | Insufficient collateral |
   | 3007 | Duplicated order id  |
   | 3020 | Unsolicited cancel |
   | 3021 | Forced cancel  |
   | 3023 | Duplicated order handle  |
   | 3031 | Price is out of range  |
   | 3032 | Order is either closed or rejected |
   | 3033 | Leverage increase not permitted |
   | 3034 | Account specific rate limit exceeded |
   | 3035 | Global rate limit exceeded |
   | 3064 | Incoming order failed to make or take |
   | 3065 | Market open interest limit exceeded |
   | 3066 | Account concentration limit exceeded |
   | 3067 | Market is expiring or expired |
   | 3071 | Action Temporarily Rejected. Please retry |
   | 3070 | Cannot place new MMP order during MMP frozen period |
   | 3082 | No active auction for this market |
   | 3083 | Auction order creation is disabled in the current phase |
   | 3084 | Auction order amendment is disabled in the current phase |
   | 3085 | Auction order cancellation is disabled in the current phase |
   | 3086 | GTX order is missing auction ID |
   | 3087 | Auction ID is not allowed on non-GTX orders |
   | 3090 | Auction orders only support MARKET and LIMIT order types |
   | 6001 | Open |
   | 6002 | Executed |
   | 6003 | Matured  |
   | 6004 | Expired  |
   | 6005 | User cancelled |
   | 6007 | Self cross prevention  |
   | 6011 | Self cross prevention amend  |
   | 6012 | Stop limit amend  |
   | 6013 | Partially filled  |
   | 6014 | Order accepted  |
   | 6015 | Filled  |
   | 6019 | MMP cancelled  |
   | 6021 | Auction order unfilled at cross |
   | 6022 | Auction order excluded by price collar |
   | 6023 | Auction order cancelled due to insufficient margin |
   | 6024 | Auction order cancelled due to bulk cancel |
   | 6026 | Order GUID does not belong to the supplied auctionId |
   | 6027 | Order cancelled: price is off-tick after tick size increase |

   # REST API

   ## Order errorCode Map

   - The `errorCode` is a field on a REST API error response which indicates why the order request was rejected.
   - The `errorCodeName` is the textual name which explains the `errorCode`.
   - While the exact wording of error messages may change, `errorCode` always refers to the same rejection reason in a general sense.
   - For instance, the `errorCode` 6023 will always refer to an order size outside the valid range.

   | errorCode | errorCodeName | Description |
   | ---------- | ---------------- | ---------------- |
   | 6006 | ORDER_BAD_PAYLOAD | Invalid order payload |
   | 6007 | ORDER_PROCESSING_EXCEPTION | Internal server error |
   | 6008 | HTTP_TRANSPORT_ERROR | Internal server error |
   | 6009 | BAD_TRANSACTION | Invalid transaction |
   | 6010 | BAD_SIGNATURE_FORMAT | Invalid signature format |
   | 6012 | INVALID_SIDE | Invalid side |
   | 6013 | INVALID_TYPE | Invalid type |
   | 6014 | INVALID_TIME_IN_FORCE | Invalid time in force |
   | 6015 | INVALID_ACCOUNT_TYPE | Invalid account type |
   | 6016 | DOUBLE_ID | Only one of clientOrderId/orderId expected |
   | 6017 | INVALID_TRANSFER_PAYLOAD | Invalid transfer payload |
   | 6018 | PRICE_MUST_BE_OF_TICK_SIZE | Price must be of tick size |
   | 6019 | BAD_PRICE_OR_QUANTITY | Bad price or quantity provided |
   | 6020 | PRICE_MUST_BE_POSITIVE | Price must be positive |
   | 6021 | INVALID_MARKET_ORDER | Invalid market order |
   | 6022 | QUANTITY_MUST_BE_POSITIVE | Quantity must be positive |
   | 6023 | ORDER_SIZE_OUTSIDE_VALID_RANGE | Order size outside valid range |
   | 6024 | INVALID_NONCE_HEADER | Invalid nonce header |
   | 6025 | INVALID_TIMESTAMP_HEADER | Invalid timestamp header |
   | 6026 | NO_MARKET_DATA | Market not available for order |
   | 6027 | INVALID_ACCOUNT_ID | Invalid account id |
   | 6028 | INVALID_SYMBOL | Invalid symbol |
   | 6029 | MISSING_SIGNATURE_HEADER | Missing signature header |
   | 6030 | MISSING_NONCE_HEADER | Missing nonce header |
   | 6031 | MISSING_TIMESTAMP_HEADER | Missing timestamp header |
   | 6032 | NO_ASSET_DATA | Asset not available for account |
   | 6033 | AUTHNZ_INVALID_SIGNATURE | Invalid signature |
   | 6034 | CANT_MAP_ACCOUNT_ID_TO_CLIENT_ID | Cannot find or create a client id for account |
   | 6035 | NONCE_MISMATCH | Nonce mismatch between command and header |
   | 6036 | TIMESTAMP_MISMATCH | Timestamp mismatch between command and header |
   | 6037 | FAILED_TO_EXTRACT_HEADERS | Invalid order payload |
   | 6038 | FAILED_TO_EXTRACT_AUTHORIZATION_HEADER | Invalid order payload |
   | 6039 | INVALID_OR_MISSING_TRADING_ACCOUNT_ID | Invalid or missing trading account ID. A valid trading account ID begins with 111 |
   | 6041 | TRANSFER_DISABLED | Transfers are disabled for this market |
   | 6042 | AMENDS_DISABLED | Amends are disabled for this market |
   | 6043 | CANCEL_DISABLED | Cancels are disabled for this market |
   | 6044 | ORDER_DISABLED | Orders are disabled for this market |
   | 6045 | MARGIN_ORDER_DISABLED | Margin orders are disabled for this market |
   | 6046 | SPOT_ORDER_DISABLED | Spot orders are disabled for this market |
   | 6050 | UNDERGOING_MAINTENANCE | The exchange is undergoing maintenance |
   | 6051 | ADD_LIQUIDITY_DISABLED | Adding liquidity is disabled for this market |
   | 6052 | REMOVE_LIQUIDITY_DISABLED | Removing liquidity is disabled for this market |
   | 6053 | INVALID_HANDLE | Invalid handle |
   | 6054 | INVALID_LIQUIDITY_ID | Invalid liquidity/instruction id |
   | 6055 | EXCHANGE_HALTED | Exchange is currently halted |
   | 6090 | FAILED_TO_TRACK_REQUEST | Failed to process request |
   | 6101 | INVALID_CANCEL_ID | Invalid cancel id |
   | 6102 | INVALID_DELAY_IN_SECONDS | Invalid delay in seconds |
   | 6103 | INVALID_COMMAND_TYPE | Invalid command type |
   | 6104 | INVALID_CLIENT_ORDER_ID | Invalid client order id |
   | 6105 | UNAUTHORIZED_COMMAND | Unauthorized to execute command |
   | 6106 | INVALID_COMMAND | Invalid command type |
   | 6107 | INVALID_REQUEST_BODY_SCHEMA | Invalid request body schema |
   | 6108 | INVALID_FEE_TIER | Invalid fee tier |
   | 6109 | INVALID_SIGNATURE | Invalid signature provided |
   | 6110 | INVALID_TIF_POST_ONLY | Invalid time in force for post only order |
   | 6111 | INVALID_TYPE_AMEND | Invalid type for amend order |
   | 6112 | AMEND_MISSING_FIELDS | Missing fields. Price, type or quantity must be provided |
   | 6114 | INVALID_MMP_CONFIGURATION_ASSET_SYMBOL | Invalid asset symbol provided in mmp configuration request |
   | 6115 | INVALID_WINDOW_TIME_IN_SECONDS | Invalid window time in seconds provided |
   | 6116 | INVALID_DELTA_LIMIT | Invalid delta limit provided |
   | 6117 | MISSING_ASSET_SYMBOL | Missing asset symbol |
   | 6118 | MISSING_FROZEN_TIME_IN_SECONDS | Frozen time in seconds must be provided |
   | 6119 | INVALID_FROZEN_TIME_IN_SECONDS | Invalid frozen time in seconds provided |
   | 6120 | MISSING_WINDOW_TIME_IN_SECONDS | Window time in seconds must be provided |
   | 6121 | INVALID_MMP_CONFIGURATION_REQUEST | Market Maker Protection configuration requires at least quantity limit or delta limit |
   | 6122 | MIN_QUANTITY_LIMIT | Quantity limit for market maker protection needs to be at least 1 if provided |
   | 6123 | MIN_DELTA_LIMIT | Delta limit for market maker protection needs to be at least 1 if provided |
   | 6124 | INVALID_QUANTITY_LIMIT | Invalid quantity limit provided |
   | 6125 | MAX_WINDOW_TIME_IN_SECONDS | Maximum window time in seconds is 600 |
   | 6126 | MAX_FROZEN_TIME_IN_SECONDS | Maximum frozen time in seconds is 3600 |
   | 6127 | INVALID_MARKET_TYPE | Invalid market type |
   | 6128 | ONLY_APPLICABLE_TO_DERIVATIVE_PRODUCTS | Only applicable to derivative products |
   | 6129 | INVALID_UNDERLYING_BASE_SYMBOL | Invalid underlying base symbol |
   | 6130 | INVALID_ORDER_ID | Invalid order id |
   | 6131 | INVALID_ORDER_TYPE_FOR_GTX | Auction orders only support MARKET and LIMIT order types |

   ## Order statusReasonCode Map

   - The `statusReasonCode` is a field on an Order which provides details on the reasoning for the current state of the order.
   - The `statusReason` is the textual description which explains the `statusReasonCode`.
   - While the exact wording of the `statusReason` may change, `statusReasonCode` always refers to the same `statusReason` in a general sense.
   - For instance, the `statusReasonCode` 2009 will always refer to an invalid market symbol.

   | statusReasonCode | statusReason |
   | ---------- |---------------- |
   | 1001 | Ok |
   | 1002 | Unable to place request  |
   | 2001 | Bad incoming request |
   | 2002 | Invalid user's client id |
   | 2003 | Invalid handle |
   | 2004 | Invalid quantity |
   | 2005 | Unknown error  |
   | 2006 | Invalid account type, account must be spot |
   | 2007 | Account already exist  |
   | 2008 | Invalid side, side must me from buy or sell  |
   | 2009 | Invalid market |
   | 2010 | Account doesn't exist  |
   | 2011 | Account types are different  |
   | 2012 | Invalid price  |
   | 2013 | Invalid order type, type must be from limit, market, stop-limit  |
   | 2015 | Exceeded maximum amount of allowed open margin orders  |
   | 2016 | Unknown request type |
   | 2017 | Invalid order id |
   | 2018 | Unknown time in force option |
   | 2020 | Margin trading is not allowed  |
   | 2021 | Exceeded maximum amount of allowed open spot orders  |
   | 2029 | Invalid request id |
   | 2035 | Invalid nonce  |
   | 2106 | Action Temporarily Rejected. Please retry |
   | 2115 | Invalid auction |
   | 3001 | Account doesn't have sufficient balance  |
   | 3002 | Order is not found |
   | 3003 | Borrowing is unavailable |
   | 3004 | Unable to adjust balance |
   | 3005 | Insufficient balance |
   | 3006 | Insufficient collateral |
   | 3007 | Duplicated order id  |
   | 3020 | Unsolicited cancel |
   | 3021 | Forced cancel  |
   | 3023 | Duplicated order handle  |
   | 3031 | Price is out of range  |
   | 3032 | Order is either closed or rejected |
   | 3047 | Leverage increase not permitted |
   | 3048 | Reached max borrowing |
   | 3049 | No more open loans available |
   | 3051 | Insufficient iou balance |
   | 3052 | Insufficient uoi balance |
   | 3059 | Reached minimum collateral requirement |
   | 3060 | Reached minimum collateral requirement |
   | 3061 | Insufficient insurance owed balance |
   | 3062 | Reached risk limit |
   | 3063 | Missing request id |
   | 3064 | Incoming order failed to make or take |
   | 3065 | Market open interest limit exceeded |
   | 3066 | Account concentration limit exceeded |
   | 3067 | Market is expiring or expired |
   | 3073 | Cannot place new MMP order during MMP frozen period |
   | 3077 | Credit settlement check failed on line of credit |
   | 3078 | Credit settlement check failed on deferred settlement |
   | 3082 | No active auction for this market |
   | 3083 | Auction order creation is disabled in the current phase |
   | 3084 | Auction order amendment is disabled in the current phase |
   | 3085 | Auction order cancellation is disabled in the current phase |
   | 3086 | GTX order is missing auction ID |
   | 3087 | Auction ID is not allowed on non-GTX orders |
   | 3090 | Auction orders only support MARKET and LIMIT order types |
   | 6001 | Open |
   | 6002 | Executed |
   | 6003 | Matured  |
   | 6004 | Expired  |
   | 6005 | User cancelled |
   | 6006 | Engine rejected |
   | 6007 | Self cross prevention  |
   | 6008 | Price out of band |
   | 6009 | User removed |
   | 6010 | CTRL removed |
   | 6011 | Self cross prevention amend  |
   | 6012 | Stop limit amend  |
   | 6013 | Partially filled  |
   | 6014 | Order accepted  |
   | 6015 | Filled  |
   | 6016 | Order amended |
   | 6017 | Unsolicited amended |
   | 6018 | Unsolicited cancelled |
   | 6019 | MMP cancelled  |
   | 6020 | Liquidation cancelled |
   | 6021 | Auction order unfilled at cross |
   | 6022 | Auction order excluded by price collar |
   | 6023 | Auction order cancelled due to insufficient margin |
   | 6024 | Auction order cancelled due to bulk cancel |
   | 6025 | Rollover cancelled |
   | 6026 | Order GUID does not belong to the supplied auctionId |
   | 6027 | Order cancelled: price is off-tick after tick size increase |
   | 6055 | Exchange is currently halted |

   ## Custody statusReasonCode Map

   - The `statusReasonCode` is a field on Custody API's withdrawal and error messages which provides details on the reasoning for the current state of the request.
   - The `statusReason` is the textual description which explains the `statusReasonCode`.
   - While the exact wording of the `statusReason` may change, `statusReasonCode` always refers to the same `statusReason` in a general sense.
   - For instance, the `statusReasonCode` 8305 will always refer to an assertion failure.

   | statusReasonCode | statusReason |
   | ---------- |---------------- |
   | 8301 | Unexpected Error |
   | 8305 | Withdraw assertion failed  |
   | 8306 | Custody bad user  |
   | 8307 | Unexpected withdraw exception  |
   | 8310 | Cannot find withdrawal destination  |
   | 8311 | Missing fields in withdraw  |
   | 8313 | Unsupported coin  |
   | 8315 | Crypto deposit not found  |
   | 8316 | Unable to allocate deposit address  |
   | 8317 | Swift code is on the restricted list  |
   | 8318 | Unsupported operation  |
   | 8319 | Custody operation has been disabled  |
   | 8320 | Address failed validation  |
   | 8322 | Bad withdrawal amount  |
   | 8327 | Invalid Login  |
   | 8329 | Unexpected destination exception  |
   | 8331 | Invalid Destination  |
   | 8332 | Bad network specified  |
   | 8333 | Bad symbol specified  |
   | 8334 | Bad authentication type |
   | 8335 | Withdrawal destination does not belong to user |
   | 8336 | Withdrawal destination not whitelisted |
   | 8399 | Unknown error |
   | 8401 | INSUFFICIENT_BALANCE (On transfer history) |
   | 8402 | FAILED_CREDIT_CHECK_LOC (On transfer history) |
   | 8403 | FAILED_CREDIT_CHECK_DEFERRED_SETTLEMENT (On transfer history) |
   | 8499 | INTERNAL_ERROR (On transfer history) |

   ## OTC Trade statusReasonCode Map

   - The `statusReasonCode` is a field on an Order which provides details on the reasoning for the current state of the order.
   - The `statusReason` is the textual description which explains the `statusReasonCode`.
   - While the exact wording of the `statusReason` may change, `statusReasonCode` always refers to the same `statusReason` in a general sense.
   - For instance, the `statusReasonCode` 9028 will always refer to an expired OTC trade.

   | statusReasonCode | statusReason |
   | --- | --- |
   | 9001 | Missing required fields |
   | 9002 | sharedMatchKey must consist of alpha-numeric characters and have length between 12 and 64 inclusive |
   | 9003 | Invalid side, side must be BUY or SELL |
   | 9004 | clientOtcTradeId must be numeric and should not start with 0 |
   | 9005 | A single OTC trade cannot have more than 25 trade legs |
   | 9006 | quantity must be positive with the same precision as the base asset |
   | 9007 | price must be positive with the same precision as the quote asset |
   | 9008 | otcTradeId must be numeric and should not start with 0 |
   | 9009 | Invalid symbol |
   | 9010 | Invalid trading account ID. A valid trading account ID begins with 111 |
   | 9011 | Missing BX-SIGNATURE header |
   | 9012 | Missing BX-NONCE header |
   | 9013 | Missing BX-TIMESTAMP header |
   | 9014 | BX-TIMESTAMP header cannot be parsed as a long integer or is outside of the valid range |
   | 9015 | BX-NONCE header cannot be parsed as a long integer, is outside valid range or is not greater than last nonce |
   | 9016 | BX-REFERRER header cannot be parsed as a long integer or is outside valid range |
   | 9017 | Invalid market type. Supported market types are: PERPETUAL, DATED_FUTURE, OPTION |
   | 9018 | Unauthorized to trade OTC |
   | 9019 | Remarks cannot exceed 255 characters long |
   | 9020 | Incoming request requires either otcTradeId or clientOtcTradeId |
   | 9021 | Cannot submit multiple trade legs for the same market in a single OTC transaction |
   | 9022 | OTC trade not found |
   | 9023 | Trade booking rejected |
   | 9024 | OTC trade already exists |
   | 9025 | Shared match key is not unique |
   | 9026 | Not distinct maker/taker role with counterparty |
   | 9027 | Counterparty trade inputs mismatch |
   | 9028 | OTC trade has expired |
   | 9029 | Invalid command type |
   | 9030 | The OTC trade is no longer eligible for acceptance |
   | 9031 | Cannot match OTC Trade on the same account |
   | 9032 | OTC Trade has expired or no longer valid for matching |
   | 9033 | Reached max leverage on this account |
   | 9034 | Fee borrowing is unavailable on this account |
   | 9035 | Borrowing is unavailable on this account, Account has open loans |
   | 9036 | OTC trade cannot be processed due to an issue with your counterparty. Contact Bullish Support |
   | 9037 | Cancelled by user |
   | 9038 | Cancelled by counterparty |
   | 9039 | Cancelled by broker |
   | 9040 | Interdealer broker cannot match OTC Trade within the same institution |
   | 9999 | Something went wrong |


   ## MMP/Other command statusReasonCode Map

   | statusReasonCode | statusReason |
   | ---------- |---------------- |
   | 2104 | Invalid MMP config request |
   | 2105 | Invalid MMP config reset request |
   | 2108 | Cannot reset MMP configuration as there are open MMP orders |
