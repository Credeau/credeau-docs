# Repeat BRE — Request

Provides decision for a repeat customer based on the information already present in the LOS.

## Endpoint

```bash
POST /execute/${client_id}/repeat_bre
```

## Authentication

Refer to the [BRE API authentication](../index.md#authentication) for headers required on all requests.

## Request Body

> ⚠️ **Note**
>
> The `input_data` differs based on how the bureau data is passed.

### Bureau API called from within the workflow

```json
{
    "user_id": "<user_id>",
    "reference_id": "<reference_id>",
    "input_data": {
        "pan_number": "<pan_number>",
        "name_aadhar": "<name_aadhar>",
        "address_aadhar": "<address_aadhar>",
        "state_aadhar": "<state_aadhar>",
        "city_aadhar": "<city_aadhar>",
        "pincode_aadhar": "<pincode_aadhar>",
        "phone": "<phone>",
        "dob": "<dob>",
        "max_dpd_last_loan": <max_dpd_last_loan>,
        "max_dpd_ever_internal": <max_dpd_ever_internal>,
        "previous_loan_amount": <previous_loan_amount>,
        "decided_tenure_last_loan": <decided_tenure_last_loan>,
        "actual_tenure_last_loan": <actual_tenure_loan_last>,
        "days_since_last_loan_closed": <days_since_last_loan_closed>,
        "number_of_loans_closed": <number_of_loans_closed>,
        "days_since_last_loan_taken": <days_since_last_loan_taken>,
        "days_since_first_loan_taken": <days_since_first_loan_taken>,
        "flag_current_default": <flag_current_default>,
        "number_of_loans_closed_with_dpd_0_full_cycle": <number_of_loans_closed_with_dpd_0_full_cycle>
    }
}
```

### Bureau API called externally

```json
{
    "user_id": "<user_id>",
    "reference_id": "<reference_id>",
    "input_data": {
        "actual_tenure_last_loan": <actual_tenure_last_loan>,
        "decided_tenure_last_loan": <decided_tenure_last_loan>,
        "days_since_first_loan": <days_since_first_loan>,
        "days_since_last_loan_closed": <days_since_last_loan_closed>,
        "total_loan_count": <total_loan_count>,
        "max_dpd_last_loan": <max_dpd_last_loan>,
        "max_dpd_ever_internal": <max_dpd_ever_internal>,
        "flag_current_default": <flag_current_default>,
        "loan_counter": <loan_counter>,
        "previous_loan_amount": <previous_loan_amount>,
        "external": {
            "bureau_type": "<bureau_format_name>",
            "bureau_raw_json": "<base64_encoded_raw_bureau_report>"
        }
    }
}
```

> ⚠️ **Note**
>
> Bureau data should be provided in the `external` section of the request payload once the user has completed **45 days** since their first loan disbursement. This allows the Repeat BRE to run Bureau Intelligence checks and incorporate bureau-based variables into the decision-making process.
>
> If the bureau fields are not provided or are left empty, the request will be treated as a user who has completed less than 45 days since their first loan disbursement, and the decision will be generated without considering bureau-based variables.

> ⚠️ **Note**
>
> We support multiple bureau formats. Please explore the format types for each bureau to find the one that matches your report structure and will go as `bureau_format_name` in request_payload:
> 
> - **CIBIL (TransUnion)**: [View supported formats](./../../../bureaugator/bureauformats/cibil_related.md) - JSON format with TUEF structure
> - **CRIF**: [View supported formats](./../../../bureaugator/bureauformats/crif_related.md) - Multiple JSON variations and XML formats
> - **Experian**: [View supported formats](./../../../bureaugator/bureauformats/experian_related.md) - JSON and XML formats with CAIS/CAPS structure
> - **Equifax**: [View supported formats](./../../../bureaugator/bureauformats/equifax_related.md) - JSON formats with ERS scoring
>
> If none of these formats match your bureau report structure, please send your sample bureau report file to **tech@credeau.com** for format analysis and support.

Encoding a bureau report (Python):

```python
import base64

def encode_base64(data: str, encoding: str='utf-8') -> str:
    '''
    Convert given string into base64 encoded string
    '''
    b64_encoded_data = base64.b64encode(bytes(data, encoding=encoding))
    return b64_encoded_data.decode(encoding)
```

## Input Data Parameters

### Bureau API called from within the workflow

| Parameter                                        | Type    | Required | Description                                              |
| ------------------------------------------------ | ------- | -------- | -------------------------------------------------------- |
| `pan_number`                                     | string  | Yes      | PAN number of the applicant                              |
| `name_aadhar`                                    | string  | Yes      | Name as per Aadhaar                                      |
| `address_aadhar`                                 | string  | Yes      | Address as per Aadhaar                                   |
| `state_aadhar`                                   | string  | Yes      | State as per Aadhaar                                     |
| `city_aadhar`                                    | string  | Yes      | City as per Aadhaar                                      |
| `pincode_aadhar`                                 | string  | Yes      | Pincode as per Aadhaar                                   |
| `phone`                                          | string  | Yes      | Phone number of the applicant                            |
| `dob`                                            | string  | Yes      | Date of birth of the applicant                           |
| `max_dpd_last_loan`                              | number  | Yes      | Maximum DPD on the last loan                             |
| `max_dpd_ever_internal`                          | number  | Yes      | Maximum DPD ever recorded internally                     |
| `previous_loan_amount`                           | number  | Yes      | Amount of the previous loan                              |
| `decided_tenure_last_loan`                       | number  | Yes      | Decided tenure of the last loan                          |
| `actual_tenure_last_loan`                        | number  | Yes      | Actual tenure of the last loan                           |
| `days_since_last_loan_closed`                    | number  | Yes      | Days since the last loan was closed                      |
| `number_of_loans_closed`                         | number  | Yes      | Total number of loans closed                             |
| `days_since_last_loan_taken`                     | number  | Yes      | Days since the last loan was taken                       |
| `days_since_first_loan_taken`                    | number  | Yes      | Days since the first loan was taken                      |
| `flag_current_default`                           | boolean | Yes      | Whether the customer is currently in default             |
| `number_of_loans_closed_with_dpd_0_full_cycle`   | number  | Yes      | Number of loans closed with DPD 0 for the full cycle     |

### Bureau API called externally

| Parameter                     | Type    | Description                                                                 |
| ----------------------------- | ------- | --------------------------------------------------------------------------- |
| `actual_tenure_last_loan`     | number  | Number of days taken by the user to fully repay their last loan             |
| `decided_tenure_last_loan`    | number  | Number of days given to the user to fully repay their last loan             |
| `days_since_first_loan`       | number  | Number of days since the user's first loan was disbursed                    |
| `days_since_last_loan_closed` | number  | Number of days since the user's last loan was disbursed                     |
| `total_loan_count`            | number  | -                                                                           |
| `max_dpd_last_loan`           | number  | Maximum Days Past Due (DPD) observed for the last disbursed loan            |
| `max_dpd_ever_internal`       | number  | Maximum Days Past Due (DPD) observed across all historical loans            |
| `flag_current_default`        | boolean | Indicator of whether the currently active loan is in default (1 = Yes, 0 = No) |
| `loan_counter`                | number  | Sequence number of the current loan being applied for (e.g., 3 means the user is applying for their 3rd loan) |
| `previous_loan_amount`        | number  | Loan amount disbursed in the most recent previous loan                      |
| `external.bureau_type`        | string  | Bureau report format                                                        |
| `external.bureau_raw_json`    | string  | Bureau raw JSON report                                                      |

## Next

See [Repeat BRE — Response](response.md) for the response structure.
