# CIBIL Bureau Formats

CIBIL (TransUnion CIBIL) provides credit reports in JSON format featuring the TUEF (TransUnion Exchange Format) structure. The reports include CIBIL scores, account information with payment history strings, inquiry details, and consumer summary data. CIBIL formats are known for their standardized payment status codes and comprehensive account tracking with detailed EMI and tenure information.

### `cibil_json`

```json
{
    "controlData": {
        "success": true
    },
    "consumerCreditData": [
        {
            "tuefHeader": {
                "headerType": "",
                "version": "12",
                "memberRefNo": "",
                "enquiryMemberUserId": "",
                "subjectReturnCode": 1,
                "enquiryControlNumber": "",
                "dateProcessed": "18042026",
                "timeProcessed": "183235"
            },
            "scores": [
                {
                    "scoreName": "CIBILTUSC3",
                    "scoreCardName": "08",
                    "scoreCardVersion": "10",
                    "scoreDate": "18042026",
                    "score": "00786"
                }
            ],
            "accounts": [
                {
                    "index": "T001",
                    "memberShortName": "NOT DISCLOSED",
                    "accountType": "05",
                    "ownershipIndicator": 1,
                    "dateOpened": "28112024",
                    "lastPaymentDate": "17102025",
                    "dateReported": "31032026",
                    "highCreditAmount": 1330000,
                    "currentBalance": 1156281,
                    "paymentHistory": "STDSTDSTDSTDSTD029029029029029029029029029029STDSTD",
                    "paymentStartDate": "01032026",
                    "paymentEndDate": "01112024",
                    "interestRate": 12.6,
                    "paymentTenure": 84,
                    "emiAmount": 23908,
                    "paymentFrequency": "03"
                }
            ],
            "enquiries": [
                {
                    "index": "I001",
                    "enquiryDate": "18042026",
                    "memberShortName": "NOT DISCLOSED",
                    "enquiryPurpose": "05",
                    "enquiryAmount": 40000
                }
            ],
            "names": [],
            "ids": [],
            "telephones": [],
            "emails": []
        }
    ],
    "consumerSummaryData": {
        "accountSummary": {
            "totalAccounts": 12,
            "overdueAccounts": 0,
            "zeroBalanceAccounts": 11,
            "highCreditAmount": 4814499,
            "currentBalance": 1156281,
            "overdueBalance": 0,
            "recentDateOpened": "28112024",
            "oldestDateOpened": "15042009"
        },
        "inquirySummary": {
            "totalInquiry": 7,
            "inquiryPast30Days": 1,
            "inquiryPast12Months": 0,
            "inquiryPast24Months": 4,
            "recentInquiryDate": "18042026"
        }
    }
}
```

### `cibil_json_v2`


```json
{
    "ICRS_SubjectInquiryByTUEF_Response": {
        "subject": [
            {
                "name": [
                    {
                        "name1": "XXXXX",
                        "name2": "",
                        "name3": "",
                        "name4": "",
                        "dob": "19910101",
                        "gender": "1",
                        "reportedDate": "20260331"
                    }
                ],
                "id": [
                    {
                        "idType": "01",
                        "idNumber": "XXXXXXXXXX",
                        "reportedDate": "20260331"
                    }
                ],
                "address": [
                    {
                        "line1": "456/10 CHHOTU RAM NAGAR",
                        "line2": "BAHADURGARH",
                        "line3": "ROHTAK",
                        "line4": "",
                        "line5": "",
                        "stateCode": "06",
                        "pinCode": "124507",
                        "reportedDate": "20260331"
                    }
                ],
                "telephone": [
                    {
                        "telephoneNumber": "0000000000",
                        "telephoneType": "01",
                        "reportedDate": "20260331"
                    }
                ],
                "email": [
                    {
                        "emailID": "someone@gmail.com",
                        "reportedDate": "20260331"
                    }
                ],
                "employment": [
                    {
                        "name": "XXXXX",
                        "occupationCode": "01",
                        "income": "25000",
                        "reportedDate": "20260331"
                    }
                ],
                "score": "<fixed-width score string; model version in chars 0-3, score name in chars 4-12, score value in chars 44-46>",
                "account": [
                    {
                        "memberShortName": "NOT DISCLOSED",
                        "accountNumber": "XXXX",
                        "accountType": "05",
                        "ownershipIndicator": 1,
                        "dateOpened": "20260305",
                        "dateClosed": "",
                        "dateOfLastPayment": "20260310",
                        "reportedDate": "20260331",
                        "highCreditAmount": 1221,
                        "creditLimit": -1,
                        "cashLimit": -1,
                        "currentBalance": 980,
                        "amountOverdue": 0,
                        "actualPaymentAmount": 250,
                        "woAmountTotal": -1, // can also be "writtenOffAmtTotal"
                        "woAmountPrincipal": -1, // can also be "writtenOffAmtPrincipal"
                        "settlementAmount": -1,
                        "rateOfInterest": 41.76,
                        "repaymentTenure": 6,
                        "EMIAmount": 250,
                        "paymentFrequency": "03",
                        "typeOfCollateral": "00",
                        "valueOfCollateral": -1,
                        "creditFacilityStatus": "",
                        "suitFiled": "00",
                        "paymentHistStartDate": "20260301",
                        "paymentHistEndDate": "20260201",
                        "paymentHistory": [0, 0]
                    }
                ],
                "inquiry": [
                    {
                        "dateOfInquiry": "20260415",
                        "memberShortName": "NOT DISCLOSED",
                        "inquiryPurpose": "05",
                        "inquiryAmount": 40000
                    }
                ]
            }
        ]
    }
}
```

### `cibil_json_v3`

```json
{
    "GetCustomerAssetsResponse": {
        "GetCustomerAssetsSuccess": {
            "Asset": {
                "TrueLinkCreditReport": {
                    "Borrower": {
                        "Gender": "Male",
                        "Birth": {
                            "date": "1991-01-01",
                            "age": "35"
                        },
                        "BorrowerName": [
                            {
                                "dateReported": "2026-03-31",
                                "Name": {
                                    "Forename": "XXXXX",
                                    "MiddleName": "",
                                    "Surname": "XXXXX"
                                }
                            }
                        ],
                        "IdentifierPartition": [
                            {
                                "Identifier": [
                                    {
                                        "dateReported": "2026-03-31",
                                        "ID": {
                                            "IdentifierName": "TaxId",
                                            "Id": "XXXXXXXXXX"
                                        }
                                    }
                                ]
                            }
                        ],
                        "BorrowerAddress": [
                            {
                                "dateReported": "2026-03-31",
                                "Dwelling": {
                                    "symbol": "R"
                                },
                                "CreditAddress": {
                                    "StreetAddress": "456/10 CHHOTU RAM NAGAR",
                                    "StreetAddress2": "",
                                    "Locality": "BAHADURGARH",
                                    "City": "ROHTAK",
                                    "Region": "06",
                                    "PostalCode": "124507"
                                }
                            }
                        ],
                        "BorrowerTelephone": [
                            {
                                "dateReported": "2026-03-31",
                                "PhoneType": {
                                    "symbol": "01"
                                },
                                "PhoneNumber": {
                                    "Number": "0000000000"
                                }
                            }
                        ],
                        "BorrowerEmail": [
                            {
                                "dateReported": "2026-03-31",
                                "Email": "someone@gmail.com"
                            }
                        ],
                        "Employer": [
                            {
                                "name": "XXXXX",
                                "dateReported": "2026-03-31",
                                "income": "25000",
                                "IncomeFreqIndicator": "M",
                                "OccupationCode": {
                                    "symbol": "01",
                                    "description": "Salaried"
                                }
                            }
                        ],
                        "CreditScore": [
                            {
                                "riskScore": "786",
                                "CreditScoreModel": {
                                    "symbol": "CIBILTUSC3"
                                }
                            }
                        ]
                    },
                    "TradeLinePartition": [
                        {
                            "accountTypeSymbol": "05",
                            "accountTypeDescription": "Personal Loan",
                            "Tradeline": {
                                "creditorName": "NOT DISCLOSED",
                                "accountNumber": "XXXX",
                                "dateOpened": "2026-03-05",
                                "dateClosed": "",
                                "dateReported": "2026-03-31",
                                "highBalance": "1221",
                                "currentBalance": "980",
                                "writtenOffAmtTotal": "-1",
                                "writtenOffPrincipal": "-1",
                                "settlementAmount": "-1",
                                "AccountDesignator": {
                                    "symbol": "1"
                                },
                                "AccountCondition": {
                                    "symbol": ""
                                },
                                "VerificationIndicator": {
                                    "symbol": "00"
                                },
                                "GrantedTrade": {
                                    "AccountType": {
                                        "symbol": "05"
                                    },
                                    "PaymentFrequency": {
                                        "symbol": "03"
                                    },
                                    "CollateralType": {
                                        "symbol": "00"
                                    },
                                    "dateLastPayment": "2026-03-10",
                                    "CreditLimit": "-1",
                                    "CashLimit": "-1",
                                    "actualPaymentAmount": "250",
                                    "amountPastDue": "0",
                                    "collateral": "-1",
                                    "interestRate": "41.76",
                                    "termMonths": "6",
                                    "EMIAmount": "250",
                                    "PayStatusHistory": {
                                        "MonthlyPayStatus": [
                                            {
                                                "date": "2026-03-01",
                                                "status": "000"
                                            },
                                            {
                                                "date": "2026-02-01",
                                                "status": "000"
                                            }
                                        ]
                                    }
                                }
                            }
                        }
                    ],
                    "InquiryPartition": [
                        {
                            "Inquiry": {
                                "inquiryDate": "2026-04-15",
                                "inquiryType": "05",
                                "amount": "40000",
                                "subscriberName": "NOT DISCLOSED"
                            }
                        }
                    ]
                }
            }
        }
    }
}
```

Notes on how the parser reads this format:

- `Gender` accepts `0`, `1`, `2`, `M`, `F`, `Male` and `Female`. Here `1` is Female and `2` is Male.
- If `Birth.date` is missing, the date of birth is built from `Birth.BirthDate.year`, `month` and `day`.
- `IdentifierName` values such as `SocialId` and `TaxId` are mapped to `AADHAAR` and `PAN`. Masked id values are kept.
- The email node key varies, so the parser also checks `EmailAddress` and `Email`. Entries can be plain strings or objects.
- The score can sit under `Borrower.CreditScore` or directly under `TrueLinkCreditReport.CreditScore`.