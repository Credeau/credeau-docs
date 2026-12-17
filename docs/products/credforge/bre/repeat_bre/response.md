# Repeat BRE — Response

Response structure for the Repeat BRE workflow.

## Success Response

> 💡 **Tip**
>
> In the following response, `output_data` → `rules_output` → `final_decision` → `Decision` is the main decision-making field, and the other fields are just there for monitoring and tracking purposes.
>
> Possible values of the `Decision` key are: `Reject`, `Approve`

### HTTP 200 OK

```json
{
  "request_id": "80ab3e0127aa492392fe8f54c94ec407",
  "user_id": "sample_user2",
  "reference_id": "sample_ref2",
  "workflow_version_path": "workflow_repeat_v1",
  "engine_history": [
    ["featurisation", "repeat_basic.v1"],
    ["rule", "repeat_basic.v1"]
  ],
  "output_data": {
    "ecm": {},
    "features": {
      "prev_output_features": {},
      "repeat_basic": {
        "approved_class": "B",
        "cbs_risk_grade": 3,
        "loan_counter": 2,
        "bureau_mobile_affordability": 10000,
        "prev_loan_amount": 1000,
        "loan_offered": 8000.0,
        "version": "v1"
      },
      "output_features": {
        "repeat_basic": {
          "approved_class": "B",
          "cbs_risk_grade": 3,
          "bureau_mobile_affordability": 10000,
          "prev_loan_amount": 1000,
          "loan_offered": 8000.0
        }
      }
    },
    "rules_output": {
      "prev_final_decision": {},
      "repeat_basic": {
        "Decision": "Approve",
        "LoanAmount": 8000.0,
        "RulesEvaluation": {
          "max_dpd_ever_or_current_default_check_failed": false,
          "max_dpd_last_loan_gt_2": false,
          "no_loan_amount_found": false,
          "repeat_bre_passed_with_approval": true,
          "default_reject": true
        },
        "DecisionReason": "repeat_bre_passed_with_approval",
        "version": "v1",
        "rule_engine_name": "repeat_basic"
      },
      "final_decision": {
        "Decision": "Approve",
        "LoanAmount": 8000.0,
        "RulesEvaluation": {
          "max_dpd_ever_or_current_default_check_failed": false,
          "max_dpd_last_loan_gt_2": false,
          "no_loan_amount_found": false,
          "repeat_bre_passed_with_approval": true,
          "default_reject": true
        },
        "DecisionReason": "repeat_bre_passed_with_approval",
        "version": "v1",
        "rule_engine_name": "repeat_basic"
      }
    },
    "is_sandbox_request": false
  }
}
```

## Response Fields

| Field                                                        | Type   | Description                                      |
| ------------------------------------------------------------ | ------ | ------------------------------------------------ |
| `request_id`                                                 | string | Unique identifier for the request                |
| `output_data.rules_output.final_decision.Decision`           | string | Final decision — `Approve`, `Reject`             |
| `output_data.rules_output.final_decision.LoanAmount`         | number | Approved loan amount                             |
| `output_data.rules_output.final_decision.ReplaymentDate`     | string | Repayment date for the approved loan             |
| `output_data.rules_output.final_decision.DecisionReason`     | string | Reason for the decision                          |
| `output_data.rules_output.final_decision.rule_engine_name`   | string | Name of the rule engine that made the decision   |

## Error Responses

Refer to the [BRE API error responses](../index.md#error-responses) for common error codes.

## Previous

See [Repeat BRE — Request](request.md) for the request structure.
