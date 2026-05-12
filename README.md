# ERPNext v15 Custom CRM Module Guide

This guide builds a production-grade CRM customization for ERPNext v15 in a separate app named `crm_custom`, installed on site `crm.localhost`.

Hard rule: never edit ERPNext or Frappe core files. All standard ERPNext behavior must be extended through a custom app, custom DocTypes, custom fields, hooks, workflows, reports, dashboards, fixtures, and migrations.

Self-hosting rule: if CRM features later use AI inference, embeddings, lead scoring, transcription, or summarization, use only private open-source/open-weight model APIs hosted by you. Do not send user, lead, customer, opportunity, email, or activity data to external hosted AI services.

## 1. Target Architecture

Use `crm_custom` as an app-level CRM extension layer:

- New CRM business records are standard DocTypes inside `crm_custom`.
- Existing ERPNext CRM records such as `Lead`, `Opportunity`, `Customer`, and `Contact` are extended with Custom Fields and DocType event hooks.
- UI behavior is added with app JavaScript through `doctype_js`.
- Background work is handled by scheduler events.
- Workflows, roles, reports, notifications, dashboards, custom fields, and property setters are exported as fixtures.
- Integration APIs are exposed as whitelisted Python methods with explicit permission checks.

Recommended feature map:

| Feature | Primary DocType / File | Purpose |
| --- | --- | --- |
| Lead Follow Up | `CRM Lead Follow Up` | Track calls, meetings, emails, next actions, missed follow-ups |
| Sales Visit | `CRM Sales Visit` | Plan and record field visits |
| Opportunity Activity | `CRM Opportunity Activity` | Track stage movement and sales actions |
| Customer Requirement | `CRM Customer Requirement` | Capture qualified requirements and commercial needs |
| Lost Reason Tracking | `CRM Lost Reason` plus custom fields | Standardize why leads/opportunities are lost |
| Task Reminder System | `CRM Task Reminder` plus scheduler | Notify users about due CRM tasks |
| Sales Executive Assignment | `CRM Sales Executive Assignment` | Assign ownership with audit history |
| Lead Escalation | `CRM Lead Escalation` plus scheduler | Escalate stale or high-priority leads |
| CRM Dashboard | reports, charts, workspace, API | Give managers pipeline visibility |
| Follow-up Notifications | `Notification`, scheduler, email | Remind owners before and after due dates |
| Opportunity Pipeline Tracking | Script Report plus activities | Track stages, values, probability, aging |

## 2. Create And Install The Custom App

Run these commands from your bench root. In a standard bench, the root contains `apps`, `sites`, `env`, and `Procfile`.

```bash
cd /path/to/frappe-bench
bench new-app crm_custom
bench --site crm.localhost install-app crm_custom
bench --site crm.localhost set-config developer_mode 1
bench --site crm.localhost migrate
bench --site crm.localhost clear-cache
bench restart
```

What each command does:

- `bench new-app crm_custom`: creates the custom app package.
- `bench --site crm.localhost install-app crm_custom`: installs the app on your site.
- `developer_mode 1`: writes DocType JSON files into the app when you create standard DocTypes from Desk.
- `migrate`: applies schema and fixtures.
- `clear-cache` and `restart`: refresh metadata, assets, and workers.

Verify installation:

```bash
bench --site crm.localhost list-apps
bench --site crm.localhost console
```

In the console:

```python
import frappe
frappe.get_installed_apps()
```

## 3. Recommended Folder Structure

After creating DocTypes and files, the app should look like this:

```text
apps/crm_custom/
  crm_custom/
    __init__.py
    hooks.py
    modules.txt
    patches.txt
    crm_custom/
      __init__.py
      api.py
      dashboard.py
      events/
        __init__.py
        lead.py
        opportunity.py
      services/
        __init__.py
        assignment.py
        notifications.py
        permissions.py
      tasks.py
      doctype/
        crm_lead_follow_up/
          crm_lead_follow_up.json
          crm_lead_follow_up.py
          crm_lead_follow_up.js
        crm_sales_visit/
          crm_sales_visit.json
          crm_sales_visit.py
          crm_sales_visit.js
        crm_opportunity_activity/
          crm_opportunity_activity.json
          crm_opportunity_activity.py
          crm_opportunity_activity.js
        crm_customer_requirement/
          crm_customer_requirement.json
          crm_customer_requirement.py
          crm_customer_requirement.js
        crm_lost_reason/
          crm_lost_reason.json
          crm_lost_reason.py
        crm_task_reminder/
          crm_task_reminder.json
          crm_task_reminder.py
          crm_task_reminder.js
        crm_sales_executive_assignment/
          crm_sales_executive_assignment.json
          crm_sales_executive_assignment.py
        crm_lead_escalation/
          crm_lead_escalation.json
          crm_lead_escalation.py
      report/
        opportunity_pipeline_tracking/
          opportunity_pipeline_tracking.json
          opportunity_pipeline_tracking.py
          opportunity_pipeline_tracking.js
        lead_follow_up_summary/
          lead_follow_up_summary.json
          lead_follow_up_summary.py
          lead_follow_up_summary.js
    public/
      js/
        lead.js
        opportunity.js
```

Naming conventions:

- DocTypes: prefix custom CRM records with `CRM`, for example `CRM Lead Follow Up`.
- Python modules: lowercase snake case, for example `crm_lead_follow_up`.
- Custom fields on ERPNext DocTypes: prefix with `crm_`, for example `crm_sales_executive`.
- Roles: prefix with `CRM`, for example `CRM Sales Executive`.
- Reports and dashboards: use clear names such as `Opportunity Pipeline Tracking`.

## 4. Hooks Configuration

Create or update `apps/crm_custom/crm_custom/hooks.py`.

```python
app_name = "crm_custom"
app_title = "CRM Custom"
app_publisher = "Your Company"
app_description = "Production CRM customizations for ERPNext"
app_email = "admin@example.com"
app_license = "MIT"

doctype_js = {
    "Lead": "public/js/lead.js",
    "Opportunity": "public/js/opportunity.js",
}

doc_events = {
    "Lead": {
        "validate": "crm_custom.crm_custom.events.lead.validate_lead",
        "after_insert": "crm_custom.crm_custom.events.lead.after_insert_lead",
        "on_update": "crm_custom.crm_custom.events.lead.on_update_lead",
    },
    "Opportunity": {
        "validate": "crm_custom.crm_custom.events.opportunity.validate_opportunity",
        "on_update": "crm_custom.crm_custom.events.opportunity.on_update_opportunity",
    },
    "CRM Lead Follow Up": {
        "validate": "crm_custom.crm_custom.doctype.crm_lead_follow_up.crm_lead_follow_up.validate_doc",
        "on_update": "crm_custom.crm_custom.doctype.crm_lead_follow_up.crm_lead_follow_up.on_update_doc",
    },
}

scheduler_events = {
    "hourly": [
        "crm_custom.crm_custom.tasks.send_due_task_reminders",
        "crm_custom.crm_custom.tasks.mark_missed_follow_ups",
        "crm_custom.crm_custom.tasks.escalate_stale_leads",
    ],
    "daily": [
        "crm_custom.crm_custom.tasks.send_daily_crm_digest",
    ],
}

fixtures = [
    {"dt": "Role", "filters": [["role_name", "in", [
        "CRM Sales Executive",
        "CRM Sales Manager",
        "CRM Admin",
    ]]]},
    {"dt": "Custom Field", "filters": [["fieldname", "like", "crm_%"]]},
    {"dt": "Property Setter", "filters": [["name", "like", "%crm_%"]]},
    {"dt": "Workflow", "filters": [["name", "like", "CRM%"]]},
    {"dt": "Workflow State", "filters": [["name", "like", "CRM%"]]},
    {"dt": "Workflow Action Master", "filters": [["name", "like", "CRM%"]]},
    {"dt": "Client Script", "filters": [["module", "=", "CRM Custom"]]},
    {"dt": "Notification", "filters": [["module", "=", "CRM Custom"]]},
    {"dt": "Dashboard Chart", "filters": [["module", "=", "CRM Custom"]]},
    {"dt": "Number Card", "filters": [["module", "=", "CRM Custom"]]},
    {"dt": "Workspace", "filters": [["module", "=", "CRM Custom"]]},
]
```

Export fixtures whenever you change workflow, roles, custom fields, dashboard cards, or notifications:

```bash
bench --site crm.localhost export-fixtures --app crm_custom
git status
```

## 5. Create The Module

In ERPNext Desk:

1. Go to `Module Def`.
2. Create `CRM Custom`.
3. Set `App Name` to `crm_custom`.
4. Save.

CLI alternative:

```bash
bench --site crm.localhost console
```

```python
import frappe

if not frappe.db.exists("Module Def", "CRM Custom"):
    frappe.get_doc({
        "doctype": "Module Def",
        "module_name": "CRM Custom",
        "app_name": "crm_custom",
    }).insert()
    frappe.db.commit()
```

Then update `apps/crm_custom/crm_custom/modules.txt`:

```text
CRM Custom
```

## 6. Roles And Permissions

Create these roles in Desk, then export fixtures:

| Role | Purpose |
| --- | --- |
| CRM Sales Executive | Own and update assigned CRM records |
| CRM Sales Manager | View team records, approve escalations, view dashboards |
| CRM Admin | Full CRM configuration access |

Recommended permission pattern:

| DocType | Sales Executive | Sales Manager | CRM Admin |
| --- | --- | --- | --- |
| CRM Lead Follow Up | Read, Write, Create if owner or assigned | Read, Write, Create, Submit | All |
| CRM Sales Visit | Read, Write, Create if owner or assigned | Read, Write, Create, Submit, Cancel | All |
| CRM Opportunity Activity | Read, Write, Create if owner or assigned | Read, Write, Create | All |
| CRM Customer Requirement | Read, Write, Create if owner or assigned | Read, Write, Create, Submit | All |
| CRM Lost Reason | Read | Read | All |
| CRM Task Reminder | Read, Write if assigned | Read, Write, Create | All |
| CRM Sales Executive Assignment | Read own | Read, Write, Create | All |
| CRM Lead Escalation | Read assigned | Read, Write, Create, Submit | All |

Use User Permissions for territory-based access where needed:

- `User Permission` for `Territory`.
- Assignment records should carry `territory` and `assigned_to`.
- Server code should check owner, assigned user, role, or manager.

## 7. Custom Fields On ERPNext DocTypes

Use `Customize Form` or a patch to add fields. Do not modify ERPNext DocType JSON directly.

Recommended fields on `Lead`:

| Field Label | Fieldname | Type | Options |
| --- | --- | --- | --- |
| CRM Sales Executive | `crm_sales_executive` | Link | User |
| CRM Lead Priority | `crm_lead_priority` | Select | Low, Medium, High, Critical |
| CRM Next Follow Up | `crm_next_follow_up` | Datetime | |
| CRM Last Follow Up | `crm_last_follow_up` | Datetime | |
| CRM Escalation Level | `crm_escalation_level` | Int | |
| CRM Lost Reason | `crm_lost_reason` | Link | CRM Lost Reason |
| CRM Lost Notes | `crm_lost_notes` | Small Text | |

Recommended fields on `Opportunity`:

| Field Label | Fieldname | Type | Options |
| --- | --- | --- | --- |
| CRM Pipeline Stage | `crm_pipeline_stage` | Select | New, Qualified, Proposal, Negotiation, Won, Lost |
| CRM Probability | `crm_probability` | Percent | |
| CRM Expected Close Date | `crm_expected_close_date` | Date | |
| CRM Last Activity | `crm_last_activity` | Datetime | |
| CRM Lost Reason | `crm_lost_reason` | Link | CRM Lost Reason |
| CRM Lost Notes | `crm_lost_notes` | Small Text | |

Export these with:

```bash
bench --site crm.localhost export-fixtures --app crm_custom
```

## 8. DocType: CRM Lost Reason

Purpose: keep lost reasons consistent for reporting and prevent free-text chaos.

Field structure:

| Fieldname | Label | Type | Required | Notes |
| --- | --- | --- | --- | --- |
| `reason_name` | Reason Name | Data | Yes | Set as title field |
| `category` | Category | Select | Yes | Pricing, Competitor, Timing, No Budget, Duplicate, Other |
| `applies_to` | Applies To | Select | Yes | Lead, Opportunity, Both |
| `requires_notes` | Requires Notes | Check | No | Force notes on sensitive reasons |
| `disabled` | Disabled | Check | No | Hide from new use |
| `description` | Description | Small Text | No | Manager guidance |

Controller: `apps/crm_custom/crm_custom/crm_custom/doctype/crm_lost_reason/crm_lost_reason.py`

```python
import frappe
from frappe.model.document import Document


class CRMLostReason(Document):
    def validate(self):
        self.reason_name = (self.reason_name or "").strip()
        if not self.reason_name:
            frappe.throw("Reason Name is required.")
```

## 9. DocType: CRM Lead Follow Up

Purpose: track every sales touchpoint and generate the next task.

Field structure:

| Fieldname | Label | Type | Required | Options |
| --- | --- | --- | --- | --- |
| `naming_series` | Series | Select | Yes | `LFU-.YYYY.-.#####` |
| `lead` | Lead | Link | Yes | Lead |
| `follow_up_datetime` | Follow Up Datetime | Datetime | Yes | |
| `channel` | Channel | Select | Yes | Call, Email, WhatsApp, Meeting, Site Visit |
| `status` | Status | Select | Yes | Pending, Done, Missed, Cancelled |
| `outcome` | Outcome | Select | No | Connected, Not Connected, Interested, Not Interested, Converted |
| `notes` | Notes | Text Editor | No | |
| `next_follow_up_datetime` | Next Follow Up Datetime | Datetime | No | |
| `sales_executive` | Sales Executive | Link | Yes | User |
| `priority` | Priority | Select | No | Low, Medium, High, Critical |
| `reminder_created` | Reminder Created | Check | No | hidden |

Controller:

```python
import frappe
from frappe.model.document import Document
from frappe.utils import now_datetime


class CRMLeadFollowUp(Document):
    def validate(self):
        validate_doc(self, None)

    def on_update(self):
        on_update_doc(self, None)


def validate_doc(doc, method=None):
    if doc.next_follow_up_datetime and doc.follow_up_datetime:
        if doc.next_follow_up_datetime <= doc.follow_up_datetime:
            frappe.throw("Next Follow Up Datetime must be after Follow Up Datetime.")

    if doc.status == "Done" and not doc.outcome:
        frappe.throw("Outcome is required when follow-up is Done.")

    if doc.sales_executive and not frappe.db.exists("User", {"name": doc.sales_executive, "enabled": 1}):
        frappe.throw("Sales Executive must be an enabled User.")


def on_update_doc(doc, method=None):
    lead_updates = {
        "crm_last_follow_up": doc.follow_up_datetime,
        "crm_sales_executive": doc.sales_executive,
    }
    if doc.next_follow_up_datetime:
        lead_updates["crm_next_follow_up"] = doc.next_follow_up_datetime

    frappe.db.set_value("Lead", doc.lead, lead_updates, update_modified=False)

    if doc.next_follow_up_datetime and not doc.reminder_created:
        reminder = frappe.get_doc({
            "doctype": "CRM Task Reminder",
            "reference_doctype": "Lead",
            "reference_name": doc.lead,
            "reminder_datetime": doc.next_follow_up_datetime,
            "assigned_to": doc.sales_executive,
            "notes": f"Next follow-up for Lead {doc.lead}",
            "status": "Open",
        })
        reminder.insert(ignore_permissions=True)
        frappe.db.set_value(doc.doctype, doc.name, "reminder_created", 1, update_modified=False)
```

Client script: `crm_lead_follow_up.js`

```javascript
frappe.ui.form.on("CRM Lead Follow Up", {
  refresh(frm) {
    if (!frm.doc.__islocal && frm.doc.status === "Pending") {
      frm.add_custom_button(__("Mark Done"), () => {
        frm.set_value("status", "Done");
        frm.save();
      });
    }
  },

  lead(frm) {
    if (frm.doc.lead) {
      frappe.db.get_value("Lead", frm.doc.lead, "crm_sales_executive").then((r) => {
        if (r.message && r.message.crm_sales_executive && !frm.doc.sales_executive) {
          frm.set_value("sales_executive", r.message.crm_sales_executive);
        }
      });
    }
  },

  follow_up_datetime(frm) {
    if (frm.doc.next_follow_up_datetime && frm.doc.follow_up_datetime > frm.doc.next_follow_up_datetime) {
      frappe.msgprint(__("Next follow-up must be after the current follow-up."));
    }
  },
});
```

Workflow:

| State | Docstatus | Allowed Role | Action |
| --- | --- | --- | --- |
| Pending | 0 | CRM Sales Executive | Mark Done, Cancel |
| Done | 1 | CRM Sales Executive | |
| Missed | 0 | CRM Sales Manager | Reschedule |
| Cancelled | 2 | CRM Sales Manager | |

## 10. DocType: CRM Sales Visit

Purpose: plan sales field visits and capture visit outcomes.

Field structure:

| Fieldname | Label | Type | Required | Options |
| --- | --- | --- | --- | --- |
| `naming_series` | Series | Select | Yes | `SV-.YYYY.-.#####` |
| `visit_type` | Visit Type | Select | Yes | Lead, Customer, Opportunity |
| `lead` | Lead | Link | Depends | Lead |
| `customer` | Customer | Link | Depends | Customer |
| `opportunity` | Opportunity | Link | Depends | Opportunity |
| `sales_executive` | Sales Executive | Link | Yes | User |
| `visit_datetime` | Visit Datetime | Datetime | Yes | |
| `location` | Location | Data | Yes | |
| `purpose` | Purpose | Small Text | Yes | |
| `status` | Status | Select | Yes | Planned, Completed, Cancelled |
| `check_in_time` | Check In Time | Datetime | No | |
| `check_out_time` | Check Out Time | Datetime | No | |
| `outcome` | Outcome | Text Editor | Required if completed | |
| `next_action` | Next Action | Small Text | No | |
| `next_follow_up_datetime` | Next Follow Up Datetime | Datetime | No | |

Controller:

```python
import frappe
from frappe.model.document import Document
from frappe.utils import now_datetime


class CRMSalesVisit(Document):
    def validate(self):
        self.validate_reference()
        self.validate_completion()

    def on_submit(self):
        if self.next_follow_up_datetime:
            self.create_follow_up()

    def validate_reference(self):
        selected = [self.lead, self.customer, self.opportunity]
        if len([value for value in selected if value]) != 1:
            frappe.throw("Select exactly one reference: Lead, Customer, or Opportunity.")

    def validate_completion(self):
        if self.status == "Completed" and not self.outcome:
            frappe.throw("Outcome is required for a completed Sales Visit.")

        if self.check_in_time and self.check_out_time and self.check_out_time < self.check_in_time:
            frappe.throw("Check Out Time cannot be before Check In Time.")

    def create_follow_up(self):
        if not self.lead:
            return

        frappe.get_doc({
            "doctype": "CRM Lead Follow Up",
            "lead": self.lead,
            "follow_up_datetime": now_datetime(),
            "next_follow_up_datetime": self.next_follow_up_datetime,
            "channel": "Site Visit",
            "status": "Done",
            "outcome": "Connected",
            "notes": self.next_action or self.outcome,
            "sales_executive": self.sales_executive,
        }).insert(ignore_permissions=True)
```

Client script:

```javascript
frappe.ui.form.on("CRM Sales Visit", {
  refresh(frm) {
    if (!frm.doc.__islocal && frm.doc.status === "Planned") {
      frm.add_custom_button(__("Check In"), () => {
        frm.set_value("check_in_time", frappe.datetime.now_datetime());
        frm.save();
      });

      frm.add_custom_button(__("Check Out"), () => {
        frm.set_value("check_out_time", frappe.datetime.now_datetime());
        frm.save();
      });
    }
  },

  visit_type(frm) {
    frm.set_value("lead", null);
    frm.set_value("customer", null);
    frm.set_value("opportunity", null);
  },
});
```

Workflow:

| State | Docstatus | Role | Action |
| --- | --- | --- | --- |
| Planned | 0 | CRM Sales Executive | Complete, Cancel |
| Completed | 1 | CRM Sales Executive | |
| Cancelled | 2 | CRM Sales Manager | |

## 11. DocType: CRM Opportunity Activity

Purpose: create an auditable timeline of opportunity movement.

Field structure:

| Fieldname | Label | Type | Required | Options |
| --- | --- | --- | --- | --- |
| `opportunity` | Opportunity | Link | Yes | Opportunity |
| `activity_datetime` | Activity Datetime | Datetime | Yes | |
| `activity_type` | Activity Type | Select | Yes | Call, Email, Meeting, Proposal, Negotiation, Site Visit, Stage Change |
| `pipeline_stage` | Pipeline Stage | Select | Yes | New, Qualified, Proposal, Negotiation, Won, Lost |
| `probability` | Probability | Percent | No | |
| `expected_close_date` | Expected Close Date | Date | No | |
| `notes` | Notes | Text Editor | No | |
| `next_step` | Next Step | Small Text | No | |
| `assigned_to` | Assigned To | Link | Yes | User |

Controller:

```python
import frappe
from frappe.model.document import Document


class CRMOpportunityActivity(Document):
    def validate(self):
        if self.probability is not None and (self.probability < 0 or self.probability > 100):
            frappe.throw("Probability must be between 0 and 100.")

    def on_update(self):
        frappe.db.set_value("Opportunity", self.opportunity, {
            "crm_pipeline_stage": self.pipeline_stage,
            "crm_probability": self.probability,
            "crm_expected_close_date": self.expected_close_date,
            "crm_last_activity": self.activity_datetime,
        }, update_modified=False)
```

Client script:

```javascript
frappe.ui.form.on("CRM Opportunity Activity", {
  opportunity(frm) {
    if (!frm.doc.opportunity) return;

    frappe.db.get_value("Opportunity", frm.doc.opportunity, [
      "crm_pipeline_stage",
      "crm_probability",
      "crm_expected_close_date",
    ]).then((r) => {
      const values = r.message || {};
      if (!frm.doc.pipeline_stage && values.crm_pipeline_stage) {
        frm.set_value("pipeline_stage", values.crm_pipeline_stage);
      }
      if (!frm.doc.probability && values.crm_probability) {
        frm.set_value("probability", values.crm_probability);
      }
      if (!frm.doc.expected_close_date && values.crm_expected_close_date) {
        frm.set_value("expected_close_date", values.crm_expected_close_date);
      }
    });
  },
});
```

## 12. DocType: CRM Customer Requirement

Purpose: collect customer needs before quoting or project handover.

Field structure:

| Fieldname | Label | Type | Required | Options |
| --- | --- | --- | --- | --- |
| `customer` | Customer | Link | No | Customer |
| `lead` | Lead | Link | No | Lead |
| `opportunity` | Opportunity | Link | No | Opportunity |
| `requirement_type` | Requirement Type | Select | Yes | Product, Service, Support, Integration, Customization |
| `priority` | Priority | Select | Yes | Low, Medium, High, Critical |
| `estimated_value` | Estimated Value | Currency | No | |
| `required_by` | Required By | Date | No | |
| `status` | Status | Select | Yes | Open, Qualified, Quoted, Won, Lost, Cancelled |
| `assigned_to` | Assigned To | Link | Yes | User |
| `description` | Description | Text Editor | Yes | |
| `lost_reason` | Lost Reason | Link | Required if Lost | CRM Lost Reason |

Controller:

```python
import frappe
from frappe.model.document import Document
from frappe.utils import getdate, today


class CRMCustomerRequirement(Document):
    def validate(self):
        if not any([self.customer, self.lead, self.opportunity]):
            frappe.throw("Select at least one of Customer, Lead, or Opportunity.")

        if self.required_by and getdate(self.required_by) < getdate(today()):
            frappe.throw("Required By cannot be in the past.")

        if self.status == "Lost" and not self.lost_reason:
            frappe.throw("Lost Reason is required when requirement is Lost.")

        if self.priority in ("High", "Critical") and not self.assigned_to:
            frappe.throw("Assigned To is required for High or Critical requirements.")
```

Workflow:

| State | Docstatus | Role | Action |
| --- | --- | --- | --- |
| Open | 0 | CRM Sales Executive | Qualify, Cancel |
| Qualified | 0 | CRM Sales Manager | Quote, Lose |
| Quoted | 0 | CRM Sales Manager | Win, Lose |
| Won | 1 | CRM Sales Manager | |
| Lost | 1 | CRM Sales Manager | |
| Cancelled | 2 | CRM Sales Manager | |

## 13. DocType: CRM Task Reminder

Purpose: centralize reminders for leads, opportunities, visits, and requirements.

Field structure:

| Fieldname | Label | Type | Required | Options |
| --- | --- | --- | --- | --- |
| `reference_doctype` | Reference DocType | Link | Yes | DocType |
| `reference_name` | Reference Name | Dynamic Link | Yes | reference_doctype |
| `reminder_datetime` | Reminder Datetime | Datetime | Yes | |
| `assigned_to` | Assigned To | Link | Yes | User |
| `status` | Status | Select | Yes | Open, Sent, Done, Cancelled |
| `notification_sent` | Notification Sent | Check | No | |
| `notes` | Notes | Small Text | No | |

Controller:

```python
import frappe
from frappe.model.document import Document


class CRMTaskReminder(Document):
    def validate(self):
        if not frappe.db.exists(self.reference_doctype, self.reference_name):
            frappe.throw("Reference document does not exist.")

        if not frappe.db.exists("User", {"name": self.assigned_to, "enabled": 1}):
            frappe.throw("Assigned To must be an enabled User.")
```

## 14. DocType: CRM Sales Executive Assignment

Purpose: maintain assignment history and support team reporting.

Field structure:

| Fieldname | Label | Type | Required | Options |
| --- | --- | --- | --- | --- |
| `reference_doctype` | Reference DocType | Link | Yes | DocType |
| `reference_name` | Reference Name | Dynamic Link | Yes | reference_doctype |
| `assigned_to` | Assigned To | Link | Yes | User |
| `assigned_by` | Assigned By | Link | Yes | User |
| `assigned_on` | Assigned On | Datetime | Yes | |
| `territory` | Territory | Link | No | Territory |
| `escalation_manager` | Escalation Manager | Link | No | User |
| `assignment_status` | Assignment Status | Select | Yes | Active, Reassigned, Closed |

Service file: `crm_custom/crm_custom/services/assignment.py`

```python
import frappe
from frappe.utils import now_datetime


SUPPORTED_ASSIGNMENT_DOCTYPES = {"Lead", "Opportunity", "Customer"}


def assign_sales_executive(reference_doctype, reference_name, assigned_to, territory=None):
    if reference_doctype not in SUPPORTED_ASSIGNMENT_DOCTYPES:
        frappe.throw("Unsupported assignment DocType.")

    if not frappe.has_permission(reference_doctype, "write", reference_name):
        frappe.throw("You do not have permission to assign this record.")

    if not frappe.db.exists("User", {"name": assigned_to, "enabled": 1}):
        frappe.throw("Assigned user must be enabled.")

    close_existing_assignments(reference_doctype, reference_name)

    assignment = frappe.get_doc({
        "doctype": "CRM Sales Executive Assignment",
        "reference_doctype": reference_doctype,
        "reference_name": reference_name,
        "assigned_to": assigned_to,
        "assigned_by": frappe.session.user,
        "assigned_on": now_datetime(),
        "territory": territory,
        "assignment_status": "Active",
    })
    assignment.insert()

    field_map = {
        "Lead": "crm_sales_executive",
        "Opportunity": "opportunity_owner",
    }
    if field_map.get(reference_doctype):
        frappe.db.set_value(reference_doctype, reference_name, field_map[reference_doctype], assigned_to)

    return assignment.name


def close_existing_assignments(reference_doctype, reference_name):
    names = frappe.get_all(
        "CRM Sales Executive Assignment",
        filters={
            "reference_doctype": reference_doctype,
            "reference_name": reference_name,
            "assignment_status": "Active",
        },
        pluck="name",
    )
    for name in names:
        frappe.db.set_value("CRM Sales Executive Assignment", name, "assignment_status", "Reassigned")
```

## 15. DocType: CRM Lead Escalation

Purpose: automatically push stale or urgent leads to managers.

Field structure:

| Fieldname | Label | Type | Required | Options |
| --- | --- | --- | --- | --- |
| `lead` | Lead | Link | Yes | Lead |
| `escalation_level` | Escalation Level | Int | Yes | |
| `escalated_to` | Escalated To | Link | Yes | User |
| `reason` | Reason | Small Text | Yes | |
| `sla_due_datetime` | SLA Due Datetime | Datetime | Yes | |
| `status` | Status | Select | Yes | Open, Acknowledged, Resolved, Cancelled |
| `resolved_on` | Resolved On | Datetime | No | |
| `resolution_notes` | Resolution Notes | Small Text | No | |

Controller:

```python
import frappe
from frappe.model.document import Document
from frappe.utils import now_datetime


class CRMLeadEscalation(Document):
    def validate(self):
        if self.status == "Resolved" and not self.resolution_notes:
            frappe.throw("Resolution Notes are required when escalation is Resolved.")

    def on_update(self):
        if self.status == "Resolved" and not self.resolved_on:
            self.db_set("resolved_on", now_datetime(), update_modified=False)
```

Workflow:

| State | Docstatus | Role | Action |
| --- | --- | --- | --- |
| Open | 0 | CRM Sales Manager | Acknowledge, Resolve |
| Acknowledged | 0 | CRM Sales Manager | Resolve |
| Resolved | 1 | CRM Sales Manager | |
| Cancelled | 2 | CRM Admin | |

## 16. Lead And Opportunity Event Hooks

Create `apps/crm_custom/crm_custom/crm_custom/events/lead.py`.

```python
import frappe
from frappe.utils import now_datetime


def validate_lead(doc, method=None):
    if doc.get("status") == "Lost":
        if not doc.get("crm_lost_reason"):
            frappe.throw("CRM Lost Reason is required when Lead is Lost.")

        lost_reason = frappe.get_cached_doc("CRM Lost Reason", doc.crm_lost_reason)
        if lost_reason.requires_notes and not doc.get("crm_lost_notes"):
            frappe.throw("CRM Lost Notes are required for this Lost Reason.")


def after_insert_lead(doc, method=None):
    if doc.get("crm_sales_executive"):
        create_initial_assignment(doc)


def on_update_lead(doc, method=None):
    if doc.has_value_changed("crm_sales_executive") and doc.get("crm_sales_executive"):
        create_initial_assignment(doc)


def create_initial_assignment(doc):
    from crm_custom.crm_custom.services.assignment import assign_sales_executive

    try:
        assign_sales_executive("Lead", doc.name, doc.crm_sales_executive, doc.get("territory"))
    except frappe.PermissionError:
        frappe.log_error(frappe.get_traceback(), "CRM Lead Assignment Permission Error")
```

Create `apps/crm_custom/crm_custom/crm_custom/events/opportunity.py`.

```python
import frappe


def validate_opportunity(doc, method=None):
    if doc.get("crm_probability") is not None and (doc.crm_probability < 0 or doc.crm_probability > 100):
        frappe.throw("CRM Probability must be between 0 and 100.")

    if doc.get("crm_pipeline_stage") == "Lost":
        if not doc.get("crm_lost_reason"):
            frappe.throw("CRM Lost Reason is required when Opportunity is Lost.")

        lost_reason = frappe.get_cached_doc("CRM Lost Reason", doc.crm_lost_reason)
        if lost_reason.requires_notes and not doc.get("crm_lost_notes"):
            frappe.throw("CRM Lost Notes are required for this Lost Reason.")


def on_update_opportunity(doc, method=None):
    if doc.has_value_changed("crm_pipeline_stage"):
        frappe.get_doc({
            "doctype": "CRM Opportunity Activity",
            "opportunity": doc.name,
            "activity_datetime": frappe.utils.now_datetime(),
            "activity_type": "Stage Change",
            "pipeline_stage": doc.crm_pipeline_stage,
            "probability": doc.crm_probability,
            "expected_close_date": doc.crm_expected_close_date,
            "assigned_to": doc.get("opportunity_owner") or frappe.session.user,
            "notes": f"Pipeline stage changed to {doc.crm_pipeline_stage}",
        }).insert(ignore_permissions=True)
```

## 17. Standard Lead Client Script

Create `apps/crm_custom/crm_custom/public/js/lead.js`.

```javascript
frappe.ui.form.on("Lead", {
  refresh(frm) {
    if (!frm.doc.__islocal) {
      frm.add_custom_button(__("New Follow Up"), () => {
        frappe.new_doc("CRM Lead Follow Up", {
          lead: frm.doc.name,
          sales_executive: frm.doc.crm_sales_executive || frappe.session.user,
          follow_up_datetime: frappe.datetime.now_datetime(),
          status: "Pending",
        });
      }, __("CRM"));

      frm.add_custom_button(__("Sales Visit"), () => {
        frappe.new_doc("CRM Sales Visit", {
          visit_type: "Lead",
          lead: frm.doc.name,
          sales_executive: frm.doc.crm_sales_executive || frappe.session.user,
          status: "Planned",
        });
      }, __("CRM"));
    }
  },

  status(frm) {
    frm.toggle_reqd("crm_lost_reason", frm.doc.status === "Lost");
    frm.toggle_reqd("crm_lost_notes", frm.doc.status === "Lost");
  },
});
```

Create `apps/crm_custom/crm_custom/public/js/opportunity.js`.

```javascript
frappe.ui.form.on("Opportunity", {
  refresh(frm) {
    if (!frm.doc.__islocal) {
      frm.add_custom_button(__("Add Activity"), () => {
        frappe.new_doc("CRM Opportunity Activity", {
          opportunity: frm.doc.name,
          activity_datetime: frappe.datetime.now_datetime(),
          pipeline_stage: frm.doc.crm_pipeline_stage || "New",
          probability: frm.doc.crm_probability,
          expected_close_date: frm.doc.crm_expected_close_date,
          assigned_to: frm.doc.opportunity_owner || frappe.session.user,
        });
      }, __("CRM"));
    }
  },

  crm_pipeline_stage(frm) {
    const is_lost = frm.doc.crm_pipeline_stage === "Lost";
    frm.toggle_reqd("crm_lost_reason", is_lost);
    frm.toggle_reqd("crm_lost_notes", is_lost);
  },
});
```

Build assets after adding JS:

```bash
bench build --app crm_custom
bench --site crm.localhost clear-cache
bench restart
```

## 18. Scheduler Tasks And Notifications

Create `apps/crm_custom/crm_custom/crm_custom/tasks.py`.

```python
import frappe
from frappe.utils import add_days, now_datetime, today


def send_due_task_reminders():
    reminders = frappe.get_all(
        "CRM Task Reminder",
        filters={
            "status": "Open",
            "notification_sent": 0,
            "reminder_datetime": ["<=", now_datetime()],
        },
        fields=["name", "reference_doctype", "reference_name", "assigned_to", "notes"],
        limit_page_length=100,
    )

    for reminder in reminders:
        send_reminder_email(reminder)
        frappe.db.set_value("CRM Task Reminder", reminder.name, {
            "notification_sent": 1,
            "status": "Sent",
        }, update_modified=False)

    frappe.db.commit()


def send_reminder_email(reminder):
    user = frappe.get_cached_doc("User", reminder.assigned_to)
    if not user.email:
        return

    frappe.sendmail(
        recipients=[user.email],
        subject=f"CRM Reminder: {reminder.reference_doctype} {reminder.reference_name}",
        message=frappe.render_template(
            """
            <p>You have a CRM reminder due.</p>
            <p><b>Reference:</b> {{ reference_doctype }} {{ reference_name }}</p>
            <p><b>Notes:</b> {{ notes or "" }}</p>
            """,
            reminder,
        ),
        delayed=True,
    )


def mark_missed_follow_ups():
    names = frappe.get_all(
        "CRM Lead Follow Up",
        filters={
            "status": "Pending",
            "follow_up_datetime": ["<", now_datetime()],
        },
        pluck="name",
        limit_page_length=200,
    )

    for name in names:
        frappe.db.set_value("CRM Lead Follow Up", name, "status", "Missed", update_modified=False)

    frappe.db.commit()


def escalate_stale_leads():
    stale_leads = frappe.get_all(
        "Lead",
        filters={
            "status": ["not in", ["Converted", "Lost"]],
            "crm_next_follow_up": ["<", now_datetime()],
            "crm_lead_priority": ["in", ["High", "Critical"]],
        },
        fields=["name", "crm_sales_executive", "crm_escalation_level", "territory"],
        limit_page_length=100,
    )

    manager = get_default_sales_manager()
    if not manager:
        return

    for lead in stale_leads:
        if open_escalation_exists(lead.name):
            continue

        level = int(lead.crm_escalation_level or 0) + 1
        frappe.get_doc({
            "doctype": "CRM Lead Escalation",
            "lead": lead.name,
            "escalation_level": level,
            "escalated_to": manager,
            "reason": "High-priority lead has overdue follow-up.",
            "sla_due_datetime": add_days(now_datetime(), 1),
            "status": "Open",
        }).insert(ignore_permissions=True)

        frappe.db.set_value("Lead", lead.name, "crm_escalation_level", level, update_modified=False)

    frappe.db.commit()


def open_escalation_exists(lead):
    return frappe.db.exists("CRM Lead Escalation", {
        "lead": lead,
        "status": ["in", ["Open", "Acknowledged"]],
    })


def get_default_sales_manager():
    users = frappe.get_all(
        "Has Role",
        filters={"role": "CRM Sales Manager", "parenttype": "User"},
        pluck="parent",
        limit_page_length=1,
    )
    return users[0] if users else None


def send_daily_crm_digest():
    managers = frappe.get_all(
        "Has Role",
        filters={"role": "CRM Sales Manager", "parenttype": "User"},
        pluck="parent",
    )
    manager_emails = [
        frappe.db.get_value("User", user, "email")
        for user in managers
        if frappe.db.get_value("User", user, "enabled")
    ]
    manager_emails = [email for email in manager_emails if email]

    if not manager_emails:
        return

    open_escalations = frappe.db.count("CRM Lead Escalation", {"status": ["in", ["Open", "Acknowledged"]]})
    missed_followups = frappe.db.count("CRM Lead Follow Up", {"status": "Missed"})

    frappe.sendmail(
        recipients=manager_emails,
        subject=f"Daily CRM Digest - {today()}",
        message=f"<p>Open escalations: {open_escalations}</p><p>Missed follow-ups: {missed_followups}</p>",
        delayed=True,
    )
```

Production notification setup:

- Create `Notification` records for `CRM Task Reminder`, `CRM Lead Escalation`, and `CRM Sales Visit`.
- Use roles and fields for recipients.
- Export them as fixtures.
- Keep complex logic in Python, not in large notification condition expressions.

## 19. Reports

### Opportunity Pipeline Tracking

Purpose: show pipeline value, probability, stage, owner, and aging.

Create a Script Report named `Opportunity Pipeline Tracking` in module `CRM Custom`.

Python file: `crm_custom/crm_custom/report/opportunity_pipeline_tracking/opportunity_pipeline_tracking.py`

```python
import frappe
from frappe.utils import date_diff, today


def execute(filters=None):
    filters = filters or {}
    columns = get_columns()
    data = get_data(filters)
    chart = get_chart(data)
    return columns, data, None, chart


def get_columns():
    return [
        {"label": "Opportunity", "fieldname": "name", "fieldtype": "Link", "options": "Opportunity", "width": 170},
        {"label": "Customer/Lead", "fieldname": "party_name", "fieldtype": "Data", "width": 180},
        {"label": "Stage", "fieldname": "crm_pipeline_stage", "fieldtype": "Data", "width": 120},
        {"label": "Probability", "fieldname": "crm_probability", "fieldtype": "Percent", "width": 110},
        {"label": "Amount", "fieldname": "opportunity_amount", "fieldtype": "Currency", "width": 120},
        {"label": "Weighted Amount", "fieldname": "weighted_amount", "fieldtype": "Currency", "width": 140},
        {"label": "Expected Close", "fieldname": "crm_expected_close_date", "fieldtype": "Date", "width": 120},
        {"label": "Aging Days", "fieldname": "aging_days", "fieldtype": "Int", "width": 100},
        {"label": "Owner", "fieldname": "opportunity_owner", "fieldtype": "Link", "options": "User", "width": 160},
    ]


def get_data(filters):
    conditions = []
    values = {}

    if filters.get("stage"):
        conditions.append("crm_pipeline_stage = %(stage)s")
        values["stage"] = filters["stage"]

    if filters.get("owner"):
        conditions.append("opportunity_owner = %(owner)s")
        values["owner"] = filters["owner"]

    where_clause = " and ".join(conditions) if conditions else "1 = 1"

    rows = frappe.db.sql(
        f"""
        select
            name,
            party_name,
            coalesce(crm_pipeline_stage, 'New') as crm_pipeline_stage,
            coalesce(crm_probability, 0) as crm_probability,
            coalesce(opportunity_amount, 0) as opportunity_amount,
            crm_expected_close_date,
            opportunity_owner,
            creation
        from `tabOpportunity`
        where {where_clause}
        order by modified desc
        """,
        values,
        as_dict=True,
    )

    for row in rows:
        row["weighted_amount"] = row.opportunity_amount * (row.crm_probability / 100)
        row["aging_days"] = date_diff(today(), row.creation)

    return rows


def get_chart(data):
    stages = {}
    for row in data:
        stages.setdefault(row.crm_pipeline_stage, 0)
        stages[row.crm_pipeline_stage] += row.weighted_amount

    return {
        "data": {
            "labels": list(stages.keys()),
            "datasets": [{"name": "Weighted Pipeline", "values": list(stages.values())}],
        },
        "type": "bar",
    }
```

JavaScript filters:

```javascript
frappe.query_reports["Opportunity Pipeline Tracking"] = {
  filters: [
    {
      fieldname: "stage",
      label: __("Stage"),
      fieldtype: "Select",
      options: "\nNew\nQualified\nProposal\nNegotiation\nWon\nLost",
    },
    {
      fieldname: "owner",
      label: __("Owner"),
      fieldtype: "Link",
      options: "User",
    },
  ],
};
```

### Lead Follow Up Summary

Purpose: manager-level view of pending, missed, and completed follow-ups.

```python
import frappe


def execute(filters=None):
    filters = filters or {}
    columns = [
        {"label": "Sales Executive", "fieldname": "sales_executive", "fieldtype": "Link", "options": "User", "width": 180},
        {"label": "Pending", "fieldname": "pending", "fieldtype": "Int", "width": 100},
        {"label": "Done", "fieldname": "done", "fieldtype": "Int", "width": 100},
        {"label": "Missed", "fieldname": "missed", "fieldtype": "Int", "width": 100},
    ]

    data = frappe.db.sql(
        """
        select
            sales_executive,
            sum(case when status = 'Pending' then 1 else 0 end) as pending,
            sum(case when status = 'Done' then 1 else 0 end) as done,
            sum(case when status = 'Missed' then 1 else 0 end) as missed
        from `tabCRM Lead Follow Up`
        group by sales_executive
        order by missed desc, pending desc
        """,
        as_dict=True,
    )

    return columns, data
```

## 20. CRM Dashboard API

Create `apps/crm_custom/crm_custom/crm_custom/dashboard.py`.

```python
import frappe


@frappe.whitelist()
def get_crm_dashboard():
    if not frappe.has_role(["CRM Sales Manager", "CRM Admin"]):
        frappe.throw("Not permitted.", frappe.PermissionError)

    return {
        "open_leads": frappe.db.count("Lead", {"status": ["not in", ["Converted", "Lost"]]}),
        "missed_follow_ups": frappe.db.count("CRM Lead Follow Up", {"status": "Missed"}),
        "open_escalations": frappe.db.count("CRM Lead Escalation", {"status": ["in", ["Open", "Acknowledged"]]}),
        "open_requirements": frappe.db.count("CRM Customer Requirement", {"status": ["in", ["Open", "Qualified"]]}),
        "pipeline": get_pipeline_summary(),
    }


def get_pipeline_summary():
    rows = frappe.db.sql(
        """
        select
            coalesce(crm_pipeline_stage, 'New') as stage,
            count(*) as count,
            sum(coalesce(opportunity_amount, 0)) as amount,
            sum(coalesce(opportunity_amount, 0) * coalesce(crm_probability, 0) / 100) as weighted_amount
        from `tabOpportunity`
        group by coalesce(crm_pipeline_stage, 'New')
        """,
        as_dict=True,
    )
    return rows
```

Use Desk to create:

- Workspace: `CRM Custom`
- Number Cards: Open Leads, Missed Follow Ups, Open Escalations, Open Requirements
- Dashboard Charts: Opportunity Pipeline by Stage, Follow Ups by Status
- Shortcuts: Lead, Opportunity, CRM Lead Follow Up, CRM Sales Visit, CRM Customer Requirement

Then export:

```bash
bench --site crm.localhost export-fixtures --app crm_custom
```

## 21. REST API Examples

Use API key and secret from an ERPNext user with the correct CRM role.

Create a Lead Follow Up:

```bash
curl -X POST "http://crm.localhost/api/resource/CRM%20Lead%20Follow%20Up" \
  -H "Authorization: token API_KEY:API_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "lead": "CRM-LEAD-2026-00001",
    "follow_up_datetime": "2026-05-12 10:00:00",
    "channel": "Call",
    "status": "Pending",
    "sales_executive": "sales@example.com",
    "priority": "High"
  }'
```

Call dashboard API:

```bash
curl "http://crm.localhost/api/method/crm_custom.crm_custom.dashboard.get_crm_dashboard" \
  -H "Authorization: token API_KEY:API_SECRET"
```

Assign a sales executive through a whitelisted method.

Create `apps/crm_custom/crm_custom/crm_custom/api.py`:

```python
import frappe
from crm_custom.crm_custom.services.assignment import assign_sales_executive


@frappe.whitelist()
def assign(reference_doctype, reference_name, assigned_to, territory=None):
    if not frappe.has_role(["CRM Sales Manager", "CRM Admin"]):
        frappe.throw("Only CRM Sales Manager or CRM Admin can assign records.", frappe.PermissionError)

    assignment_name = assign_sales_executive(reference_doctype, reference_name, assigned_to, territory)
    return {"assignment": assignment_name}
```

API call:

```bash
curl -X POST "http://crm.localhost/api/method/crm_custom.crm_custom.api.assign" \
  -H "Authorization: token API_KEY:API_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "reference_doctype": "Lead",
    "reference_name": "CRM-LEAD-2026-00001",
    "assigned_to": "sales@example.com",
    "territory": "United Arab Emirates"
  }'
```

## 22. Workflow Configuration Checklist

Create workflows from Desk:

1. Go to `Workflow`.
2. Create workflow with name starting `CRM`.
3. Assign the target DocType.
4. Set `Is Active`.
5. Define states, transitions, allowed roles, and optional conditions.
6. Save and test with users in each role.
7. Export fixtures.

Important: if a workflow uses docstatus `1` or `2`, enable `Is Submittable` on that DocType. If you want a record to stay editable throughout the process, keep all workflow states at docstatus `0`.

Recommended workflows:

| Workflow | Target DocType | Field |
| --- | --- | --- |
| CRM Lead Follow Up Workflow | CRM Lead Follow Up | `status` |
| CRM Sales Visit Workflow | CRM Sales Visit | `status` |
| CRM Requirement Workflow | CRM Customer Requirement | `status` |
| CRM Lead Escalation Workflow | CRM Lead Escalation | `status` |
| CRM Opportunity Pipeline Workflow | Opportunity | `crm_pipeline_stage` |

For the Opportunity workflow, keep it simple and avoid fighting ERPNext standard statuses. Use `crm_pipeline_stage` for CRM-specific stage tracking, and let ERPNext keep its own document lifecycle.

## 23. Permissions And Security Best Practices

- Never use `ignore_permissions=True` in user-triggered API methods unless you first perform explicit role and document permission checks.
- Use `frappe.has_permission(doctype, "write", docname)` before changing existing ERPNext documents.
- Use `frappe.has_role()` for role-gated dashboard and assignment APIs.
- Prefer Query Builder or parameterized `frappe.db.sql` with values.
- Do not expose unrestricted `allow_guest=True` CRM APIs.
- Do not store API secrets in app files.
- Keep email templates free of private data unless recipients are validated.
- Add `User Permission` records for territory or branch-based access.
- Review `Role Permission Manager` after every new DocType.
- Keep manager dashboards role-restricted.
- For private self-hosted AI features, call only internal model endpoints over your private network.

## 24. Deployment And Migration Commands

Development cycle:

```bash
bench --site crm.localhost migrate
bench build --app crm_custom
bench --site crm.localhost clear-cache
bench restart
```

After creating or changing fixtures:

```bash
bench --site crm.localhost export-fixtures --app crm_custom
git status
```

Install on another site:

```bash
bench --site production.site install-app crm_custom
bench --site production.site migrate
bench build --app crm_custom
bench --site production.site clear-cache
bench restart
```

Production update:

```bash
cd /path/to/frappe-bench/apps/crm_custom
git pull
cd /path/to/frappe-bench
bench --site production.site migrate
bench build --app crm_custom
bench restart
```

## 25. Debugging Methods

Useful commands:

```bash
bench --site crm.localhost console
bench --site crm.localhost mariadb
bench --site crm.localhost execute crm_custom.crm_custom.tasks.send_due_task_reminders
bench --site crm.localhost execute crm_custom.crm_custom.tasks.escalate_stale_leads
bench worker --queue short
bench schedule
bench doctor
tail -f logs/web.log
tail -f logs/worker.log
tail -f logs/scheduler.log
```

Inspect DocType metadata:

```python
import frappe
meta = frappe.get_meta("CRM Lead Follow Up")
[(df.fieldname, df.fieldtype) for df in meta.fields]
```

Check scheduler:

```python
import frappe
frappe.get_doc("Scheduled Job Type", "crm_custom.crm_custom.tasks.send_due_task_reminders")
```

Test permissions:

```python
frappe.set_user("sales@example.com")
frappe.has_permission("CRM Lead Follow Up", "create")
```

## 26. Common Errors And Fixes

| Error | Cause | Fix |
| --- | --- | --- |
| DocType JSON not created | Developer mode disabled | `bench --site crm.localhost set-config developer_mode 1`, then save DocType again |
| ImportError for controller | Wrong module path or class name | Match folder, file, and class naming |
| JS not loading | Assets not built or hook path wrong | `bench build --app crm_custom`, clear cache, restart |
| Fixture not applied | Fixture filter missed record | Check `hooks.py` fixture filters and export again |
| Workflow buttons missing | User lacks allowed role or workflow inactive | Assign role, activate workflow, clear cache |
| Permission denied in scheduler | Scheduler uses background context | Use `ignore_permissions=True` only after validating internal job logic |
| Unknown column `crm_*` | Custom field missing on target site | Export fixtures, migrate target site |
| Duplicate assignment rows | Existing assignment not closed | Call `close_existing_assignments()` before insert |
| Emails not sent | Email account or worker issue | Check Email Account, queue, worker logs |

## 27. Git Workflow

Initialize and commit the app:

```bash
cd /path/to/frappe-bench/apps/crm_custom
git init
git add .
git commit -m "Initialize crm_custom app"
```

Feature branch flow:

```bash
git checkout -b feature/crm-lead-follow-up
bench --site crm.localhost migrate
bench --site crm.localhost export-fixtures --app crm_custom
git status
git add crm_custom
git commit -m "Add CRM lead follow-up tracking"
```

Before merging:

```bash
bench --site crm.localhost migrate
bench build --app crm_custom
bench --site crm.localhost clear-cache
bench --site crm.localhost execute crm_custom.crm_custom.tasks.send_due_task_reminders
```

Commit rules:

- Keep DocType JSON, controllers, reports, JS, fixtures, and patches in the same feature commit when they belong together.
- Do not commit `sites`, logs, private configs, backups, or secrets.
- Review fixture diffs carefully because Desk changes can export more records than expected.

## 28. ERPNext CRM Best Practices

- Use ERPNext `Lead`, `Opportunity`, `Customer`, `Contact`, `Address`, `Territory`, and `Sales Person` where possible.
- Add custom DocTypes for behavior ERPNext does not model cleanly, such as visit reports and escalation records.
- Use Link fields instead of text references.
- Use Dynamic Link only when one record can point to multiple DocTypes.
- Keep status fields controlled by workflows.
- Keep audit-heavy records append-only where possible, especially activities and assignments.
- Prefer reports over custom dashboard pages unless users need a specialized interaction.
- Keep automation idempotent: scheduler jobs should be safe to run more than once.
- Use migrations and fixtures so production can be rebuilt from Git.
- Keep manager-only data behind roles and user permissions.

## 29. Professional Build Order

Build in this sequence:

1. Create app and module.
2. Create roles.
3. Create `CRM Lost Reason`.
4. Add custom fields to `Lead` and `Opportunity`.
5. Create `CRM Lead Follow Up`.
6. Create `CRM Task Reminder`.
7. Add scheduler reminders.
8. Create `CRM Sales Visit`.
9. Create `CRM Opportunity Activity`.
10. Create `CRM Customer Requirement`.
11. Create assignment and escalation DocTypes.
12. Add event hooks for Lead and Opportunity.
13. Add client scripts for Lead and Opportunity.
14. Create workflows.
15. Create reports.
16. Create workspace, charts, number cards, and notifications.
17. Export fixtures.
18. Run migration on a clean test site.
19. Test with real roles, not Administrator only.
20. Commit to Git and deploy.

## 30. Clean Test Checklist

On a fresh test site:

```bash
bench new-site crm-test.localhost
bench --site crm-test.localhost install-app erpnext
bench --site crm-test.localhost install-app crm_custom
bench --site crm-test.localhost migrate
```

Then test:

- Sales Executive can create a Lead Follow Up.
- Manager can see team follow-ups and escalations.
- Lost Lead requires Lost Reason.
- Lost Opportunity requires Lost Reason.
- Follow-up creates a Task Reminder.
- Scheduler sends due reminders.
- High-priority overdue lead creates an escalation.
- Opportunity Activity updates opportunity pipeline fields.
- Reports load with filters.
- Workspace cards and charts load for managers.
- User without CRM roles cannot access manager dashboard API.
