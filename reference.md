# Reference
## Billing
<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">get_balance_summary</a>() -> BalanceSummaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/billing/balances
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.get_balance_summary()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">list_charge_types</a>() -> ChargeTypeListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every charge type the charge history can be filtered by, with its name.
New types can be added at any time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.list_charge_types()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">list_charges</a>(...) -> ChargeListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Paginated, filterable charge history for an account.
Returns charges with entity context (phone number, flow name, contact name)
from the first associated cost line item.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment
import datetime

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.list_charges(
    start_date=datetime.datetime.fromisoformat("2026-01-01T00:00:00+00:00"),
    end_date=datetime.datetime.fromisoformat("2026-01-31T23:59:59+00:00"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of items to return (default: 20, max: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of items to skip (default: 0)
    
</dd>
</dl>

<dl>
<dd>

**charge_type:** `typing.Optional[ChargeTypeDb]` — Only charges of this type
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[ChargeStatus]` — Only charges with this status
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[datetime.datetime]` — Only charges created at or after this timestamp
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.datetime]` — Only charges created at or before this timestamp
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">get_charge_detail</a>(...) -> ChargeDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Detailed charge view with cost line items breakdown.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.get_charge_detail(
    charge_id="chargeId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**charge_id:** `str` — Charge ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">get_billing_cost_breakdown</a>(...) -> AnalyticsCostBreakdownResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get account-level cost breakdown by category with drill-down to calls.

## Query Parameters
- `period`: `today`, `week`, `month`, or `custom` (default: `week`)
- `startDate`: Required when `period=custom`
- `endDate`: Required when `period=custom`

## Response
Returns total costs, breakdown by category (LLM, STT, TTS, telephony),
breakdown by flow, and recent calls with individual cost breakdowns.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.get_billing_cost_breakdown()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**period:** `typing.Optional[str]` — Time period: today, week, month, or custom
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[str]` — Start date for custom period
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — End date for custom period
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">get_billing_call_cost_breakdown</a>(...) -> CallCostBreakdownResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get detailed cost breakdown for a single call with line items.

Returns all cost line items including usage data (tokens, seconds, characters)
and rate information for each cost component.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.get_billing_call_cost_breakdown(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">get_billing_campaign_cost_breakdown</a>(...) -> CampaignCostBreakdownResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the total cost of a campaign's calls with a per-call summary.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.get_billing_campaign_cost_breakdown(
    campaign_id="campaignId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">get_phone_cost_breakdown</a>(...) -> PhoneCostBreakdownResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns everything billed for a phone number: the purchase and every
monthly rental.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.get_phone_cost_breakdown(
    phone_id="phoneId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**phone_id:** `str` — Phone number ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">list_invoices</a>(...) -> InvoiceListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/billing/invoices
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.list_invoices()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Page size
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Page offset
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">get_invoice</a>(...) -> InvoiceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/billing/invoices/{invoiceId}
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.get_invoice(
    invoice_id="invoiceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invoice_id:** `str` — Invoice ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">get_transaction_history</a>(...) -> BalanceTransactionListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/billing/transactions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.get_transaction_history()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/talkif/billing/client.py">get_public_pricing</a>() -> PublicPricingResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Public endpoint — no authentication required.
Returns telephony rates, the platform fee, phone number and recording
storage pricing, account limits, and monthly plans and the launch offer
while they are on sale.

LLM/STT/TTS pricing is served by `GET /api/v1/models/*` with richer data
(capabilities, languages, use-case filtering).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.billing.get_public_pricing()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Calls
<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">list_calls</a>(...) -> CallListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the account's calls, newest first, with optional filters. Use `status` to narrow to live calls (for example `inprogress`), `flowId` / `campaignId` / `contactId` to scope by resource, and `startDate` / `endDate` for a time window.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.list_calls()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of items to return (default: 20, max: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of items to skip for pagination (default: 0)
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[datetime.datetime]` — Only include calls after this timestamp (inclusive)
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.datetime]` — Only include calls before this timestamp (inclusive)
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[CallStatus]` — Filter by call status
    
</dd>
</dl>

<dl>
<dd>

**direction:** `typing.Optional[CallDirection]` — Filter by call direction
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[CallSource]` — Filter by call source (direct, scheduled, campaign)
    
</dd>
</dl>

<dl>
<dd>

**phone_number:** `typing.Optional[str]` — Filter by phone number — matches either the from or to number (E.164)
    
</dd>
</dl>

<dl>
<dd>

**is_lead:** `typing.Optional[bool]` — Filter by whether the call was triggered by a Meta lead form (true = lead-driven only)
    
</dd>
</dl>

<dl>
<dd>

**flow_id:** `typing.Optional[str]` — Filter by flow ID
    
</dd>
</dl>

<dl>
<dd>

**contact_id:** `typing.Optional[str]` — Filter by contact ID
    
</dd>
</dl>

<dl>
<dd>

**schedule_id:** `typing.Optional[str]` — Filter by schedule ID (for scheduled calls)
    
</dd>
</dl>

<dl>
<dd>

**campaign_id:** `typing.Optional[str]` — Filter by campaign ID (for campaign calls)
    
</dd>
</dl>

<dl>
<dd>

**provider_type:** `typing.Optional[CallProviderType]` — Filter by telephony provider type (channel)
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` 

Free-text search across the contact name and the raw from/to phone
numbers (case-insensitive substring). Matches calls to/from numbers that
were never saved as contacts.
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[CallSortField]` — Field to sort results by (default: creation time)
    
</dd>
</dl>

<dl>
<dd>

**sort_direction:** `typing.Optional[SortDirection]` — Sort direction for `sortBy` (default: desc)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">make_call</a>(...) -> MakeCallResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/calls

SECURITY: Verifies account access, phone ownership, provider ownership, flow ownership

Returns:
- 201 Created: Call initiated immediately (capacity available)
- 202 Accepted: Call queued for later processing (system busy)
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.make_call(
    flow_id="550e8400-e29b-41d4-a716-446655440000",
    from_number="+15559876543",
    provider_id="550e8400-e29b-41d4-a716-446655440000",
    to_number="+15551234567",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID to use for the AI conversation
    
</dd>
</dl>

<dl>
<dd>

**from_number:** `str` — Caller phone number in E.164 format, must be owned by the account
    
</dd>
</dl>

<dl>
<dd>

**provider_id:** `str` — Provider ID to route the call through
    
</dd>
</dl>

<dl>
<dd>

**to_number:** `str` — Destination phone number in E.164 format (emergency numbers blocked)
    
</dd>
</dl>

<dl>
<dd>

**contact_id:** `typing.Optional[str]` — Contact ID to associate with this call
    
</dd>
</dl>

<dl>
<dd>

**flow_version:** `typing.Optional[str]` — Flow version to use, defaults to current published version
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, typing.Any]]` 

Additional metadata to attach to the call. Key names the platform
reserves for its own use are dropped.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">list_call_actions</a>(...) -> CallActionListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What people still have to do after the account's calls, most important
first, then newest first. Lists open actions unless `status` says otherwise.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.list_call_actions()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**status:** `typing.Optional[ActionStatus]` — Which actions to list (default: open)
    
</dd>
</dl>

<dl>
<dd>

**importance:** `typing.Optional[ActionImportance]` — Only actions of this importance
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of items to return (default: 20, max: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of items to skip (default: 0)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">update_call_action</a>(...) -> CallAction</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks an action done or dismissed, or reopens it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.update_call_action(
    action_id="actionId",
    status="open",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**action_id:** `str` — Action ID
    
</dd>
</dl>

<dl>
<dd>

**status:** `ActionStatus` — The new status; `open` reopens a closed action
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">list_active_calls</a>(...) -> CallListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the account's calls that are still live (queued, ringing or in
progress), newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.list_active_calls()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return (1-100, default 10)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip (default 0)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">list_call_history</a>(...) -> CallListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Same result as `GET /api/v1/calls`: the account's calls, newest first,
with the same filters. Prefer `GET /api/v1/calls` in new integrations.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.list_call_history()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of items to return (default: 20, max: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of items to skip for pagination (default: 0)
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[datetime.datetime]` — Only include calls after this timestamp (inclusive)
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.datetime]` — Only include calls before this timestamp (inclusive)
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[CallStatus]` — Filter by call status
    
</dd>
</dl>

<dl>
<dd>

**direction:** `typing.Optional[CallDirection]` — Filter by call direction
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[CallSource]` — Filter by call source (direct, scheduled, campaign)
    
</dd>
</dl>

<dl>
<dd>

**phone_number:** `typing.Optional[str]` — Filter by phone number — matches either the from or to number (E.164)
    
</dd>
</dl>

<dl>
<dd>

**is_lead:** `typing.Optional[bool]` — Filter by whether the call was triggered by a Meta lead form (true = lead-driven only)
    
</dd>
</dl>

<dl>
<dd>

**flow_id:** `typing.Optional[str]` — Filter by flow ID
    
</dd>
</dl>

<dl>
<dd>

**contact_id:** `typing.Optional[str]` — Filter by contact ID
    
</dd>
</dl>

<dl>
<dd>

**schedule_id:** `typing.Optional[str]` — Filter by schedule ID (for scheduled calls)
    
</dd>
</dl>

<dl>
<dd>

**campaign_id:** `typing.Optional[str]` — Filter by campaign ID (for campaign calls)
    
</dd>
</dl>

<dl>
<dd>

**provider_type:** `typing.Optional[CallProviderType]` — Filter by telephony provider type (channel)
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` 

Free-text search across the contact name and the raw from/to phone
numbers (case-insensitive substring). Matches calls to/from numbers that
were never saved as contacts.
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[CallSortField]` — Field to sort results by (default: creation time)
    
</dd>
</dl>

<dl>
<dd>

**sort_direction:** `typing.Optional[SortDirection]` — Sort direction for `sortBy` (default: desc)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">create_webrtc_call</a>(...) -> CreateWebRtcCallResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts a browser call against the published version of a flow and
assigns an agent to it. Send the SDP offer next with
`POST /api/v1/calls/webrtc/{callId}/offer`. To try unpublished changes,
use `POST /api/v1/calls/webrtc/test`. The call is billed like any other
call and needs a positive balance.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.create_webrtc_call(
    flow_id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID to use for the AI conversation
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, typing.Any]]` 

Additional metadata to attach to the call. Key names the platform
reserves for its own use are dropped.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">get_webrtc_ice_servers</a>() -> IceServersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns STUN/TURN servers with short-lived credentials issued for this
request. Fetch them before creating the peer connection and fetch new ones
for each call; they stop working after `ttl` seconds.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.get_webrtc_ice_servers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">create_webrtc_test_call</a>(...) -> CreateWebRtcCallResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts a browser call that runs the flow definition sent in the request
instead of the published version, so changes can be tried before
publishing. The definition is validated first. The call is recorded with
version `draft` and billed like any other call.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif, FlowDefinition, AgentDefinition, ServiceDefinition
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.create_webrtc_test_call(
    definition=FlowDefinition(
        initial_node="main_agent_1",
        nodes={
            "key": AgentDefinition(
                name="Appointment Reminder",
                type="main_agent",
            )
        },
        services=ServiceDefinition(),
    ),
    flow_id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**definition:** `FlowDefinition` — Flow definition to run instead of the published version
    
</dd>
</dl>

<dl>
<dd>

**flow_id:** `str` — Flow ID to test with a draft definition
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, typing.Any]]` 

Additional metadata to attach to the call. Key names the platform
reserves for its own use are dropped.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">get_webrtc_call</a>(...) -> CallResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the current state of a browser call.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.get_webrtc_call(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">cancel_webrtc_call</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gives up a browser call before its SDP offer was sent, for example when
the caller leaves the call screen. The agent reserved for the call is
released at once and the call ends as `canceled`; an agent that never
connected is not billed. A call that already started is hung up, as with
`POST /api/v1/calls/{callId}/end`. Canceling an ended call does nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.cancel_webrtc_call(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">relay_webrtc_offer</a>(...) -> WebRtcOfferResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends the browser's SDP offer to the call's agent and returns the SDP
answer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.relay_webrtc_offer(
    call_id="callId",
    sdp="v=0\r\no=- 0 0 IN IP4 127.0.0.1\r\n...",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request:** `WebRtcOfferRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">get_call_details</a>(...) -> CallResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/calls/:callId
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.get_call_details(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">analyze_call</a>(...) -> typing.Optional[CallInsights]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/calls/:callId/analyze

Generates AI-powered insights from the call transcript:
- Summary (2-3 sentences)
- Sentiment analysis (positive/neutral/negative + confidence)
- Detected intents
- Key topics discussed
- Action items
- Call outcome

This endpoint is always available regardless of account auto-analysis settings.
Can be used to:
- Analyze calls that weren't auto-analyzed
- Re-analyze calls with updated AI model

Requires the call to be in a terminal state (COMPLETED/FAILED/etc.)
and have a transcript available. Refused while the automatic analysis of
the call is still running (`analysisStatus` on the call details).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.analyze_call(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">get_call_details_full</a>(...) -> CallDetailsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns comprehensive call information including:
- Basic call data
- Contact info (name, phone, email, company)
- Flow info (name, version)
- Transcript (structured messages with timestamps)
- AI Analysis (summary, sentiment, intents, topics, action items, outcome)
- Cost breakdown (LLM, TTS, STT, Telephony with details)
- Quality metrics (MOS, jitter, latency, packet loss)
- Timeline events
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.get_call_details_full(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">end_active_call</a>(...) -> CallResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Hangs up a live call immediately. Idempotent: a call that has already
ended returns its current state without error. The returned status may
still read as in progress for a moment; the final status follows once
the carrier confirms the hangup.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.end_active_call(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">get_call_recording</a>(...) -> RecordingUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a time-limited presigned URL for recording playback. Fetch the
audio directly from that URL.

Requires the call to belong to the account and to have
`recordingStatus = ready`; recording must be enabled for the account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.get_call_recording(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">delete_call_recording</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

DELETE /api/v1/calls/:callId/recording → 204

Charges for actual storage duration before deletion (billing at lifecycle end).
Uses idempotency key to prevent double-charging if racing with retention job.

Owner or admin only: deleting a recording destroys data the account may
need to keep. With an API key, the key's creator must be an owner or admin.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.delete_call_recording(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">get_call_transcript</a>(...) -> CallTranscriptResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/calls/:callId/transcript
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.get_call_transcript(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.calls.<a href="src/talkif/calls/client.py">stream_call_events</a>()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Opens a WebSocket that streams live call events for the account. Send a
standard WebSocket upgrade request (`Connection: Upgrade`,
`Upgrade: websocket`) with your API key in the `Authorization` header; the
server answers `101 Switching Protocols`. OpenAPI cannot describe the
messages exchanged after the upgrade, so they are listed here.

**Client → server** (JSON text frames, `type` field):
- `{"type":"subscribe","call_id":"<uuid>","replay":true}` follows one call;
  `replay` first sends the call's earlier events, once per call on a
  connection (a repeated request subscribes without them). Omit `call_id`
  to follow every call in the account.
- `{"type":"unsubscribe","call_id":"<uuid>"}` stops following a call (or the
  account-wide stream when `call_id` is omitted).
- `{"type":"ping"}`: the server answers `pong`.

**Server → client**: every frame is an envelope
`{"v":1,"type":"<event>","call_id":"<uuid>","seq":42,"ts":1767225600000,"data":{...}}`.
`seq` increases by one per frame on a connection, so a gap means frames were
dropped. Per-call event types: `status`, `error`, `transcript`, `interim`,
`tts`, `tts_word`, `speech`, `turn`, `node_transition`, `recording`,
`voicemail`. Account-wide event types: `call.created`, `call.status`,
`call.ended`. Under backpressure only `interim`, `tts` and `tts_word` frames
may be dropped. Events of one call can arrive out of order across types;
do not rely on cross-type ordering.

The server pings every 25 seconds and closes an idle connection after 5
minutes without any inbound frame.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.calls.stream_call_events()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Campaigns
<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">list_campaigns</a>(...) -> CampaignListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.list_campaigns()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**status:** `typing.Optional[CampaignStatus]` — Filter by status
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Case-insensitive search over name and description
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">create_campaign</a>(...) -> CampaignResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.create_campaign(
    flow_id="550e8400-e29b-41d4-a716-446655440000",
    from_phone_number="+15551234567",
    name="January Outreach",
    provider_id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow (conversation script) to use for all calls
    
</dd>
</dl>

<dl>
<dd>

**from_phone_number:** `str` — Caller ID phone number in E.164 format
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — Human-readable name for the campaign
    
</dd>
</dl>

<dl>
<dd>

**provider_id:** `str` — VoIP provider to route calls through
    
</dd>
</dl>

<dl>
<dd>

**allowed_days:** `typing.Optional[typing.List[int]]` — DEPRECATED: Use call_windows instead. Allowed days of week (1=Monday through 7=Sunday)
    
</dd>
</dl>

<dl>
<dd>

**call_windows:** `typing.Optional[typing.List[CallWindowRequest]]` — Call time windows in UTC, if empty or not provided calls are allowed anytime
    
</dd>
</dl>

<dl>
<dd>

**concurrent_calls:** `typing.Optional[int]` — Maximum number of simultaneous calls (1-50), defaults to 5
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Optional description of the campaign purpose
    
</dd>
</dl>

<dl>
<dd>

**earliest_call_time:** `typing.Optional[str]` — DEPRECATED: Use call_windows instead. Earliest time to call (HH:MM)
    
</dd>
</dl>

<dl>
<dd>

**end_at:** `typing.Optional[datetime.datetime]` — End time after which the campaign auto-pauses, must be after start_at
    
</dd>
</dl>

<dl>
<dd>

**latest_call_time:** `typing.Optional[str]` — DEPRECATED: Use call_windows instead. Latest time to call (HH:MM)
    
</dd>
</dl>

<dl>
<dd>

**respect_contact_timezone:** `typing.Optional[bool]` — Whether to check each contact's timezone before calling, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**start_at:** `typing.Optional[datetime.datetime]` — Scheduled start time, if null user must manually start the campaign
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">campaign_status_counts</a>() -> CampaignStatusCountsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns how many of the account's campaigns are in each status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.campaign_status_counts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">get_campaign</a>(...) -> CampaignResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.get_campaign(
    campaign_id="campaignId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">update_campaign</a>(...) -> CampaignResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.update_campaign(
    campaign_id="campaignId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**allowed_days:** `typing.Optional[typing.List[int]]` — DEPRECATED: Use call_windows instead. Allowed days of week (1=Monday through 7=Sunday)
    
</dd>
</dl>

<dl>
<dd>

**call_windows:** `typing.Optional[typing.List[CallWindowRequest]]` — Call time windows in UTC, replaces all existing windows (empty array clears all)
    
</dd>
</dl>

<dl>
<dd>

**concurrent_calls:** `typing.Optional[int]` — Maximum number of simultaneous calls (1-50)
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Optional description of the campaign purpose
    
</dd>
</dl>

<dl>
<dd>

**earliest_call_time:** `typing.Optional[str]` — DEPRECATED: Use call_windows instead. Earliest time to call (HH:MM)
    
</dd>
</dl>

<dl>
<dd>

**end_at:** `typing.Optional[datetime.datetime]` — End time after which the campaign auto-pauses, must be after start_at
    
</dd>
</dl>

<dl>
<dd>

**latest_call_time:** `typing.Optional[str]` — DEPRECATED: Use call_windows instead. Latest time to call (HH:MM)
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Human-readable name for the campaign
    
</dd>
</dl>

<dl>
<dd>

**respect_contact_timezone:** `typing.Optional[bool]` — Whether to check each contact's timezone before calling
    
</dd>
</dl>

<dl>
<dd>

**start_at:** `typing.Optional[datetime.datetime]` — Scheduled start time, must be in the future if provided
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">delete_campaign</a>(...)</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.delete_campaign(
    campaign_id="campaignId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">cancel_campaign</a>(...)</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.cancel_campaign(
    campaign_id="campaignId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">list_campaign_contacts</a>(...) -> CampaignContactListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.list_campaign_contacts(
    campaign_id="campaignId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[CampaignContactStatus]` — Filter by derived contact status
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Case-insensitive search over phone number, name and email
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return (1-100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">add_campaign_contacts</a>(...) -> AddedResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.add_campaign_contacts(
    campaign_id="campaignId",
    contact_ids=[
        "contactIds"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**contact_ids:** `typing.List[str]` — List of contact IDs to add (1-1000 per request)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">remove_campaign_contacts</a>(...) -> RemovedResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.remove_campaign_contacts(
    campaign_id="campaignId",
    campaign_contact_ids=[
        "campaignContactIds"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**campaign_contact_ids:** `typing.List[str]` — Campaign contact IDs to remove (1-1000), use IDs from the list contacts response
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">bulk_add_campaign_contacts</a>(...) -> BulkAddContactsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Bulk add contacts to a campaign using filter criteria.

Instead of passing individual contact IDs, pass filter criteria:
- `tags`: Filter by contact tags (with `tagMode` for ANY/ALL matching)
- `company`: Filter by company name (exact match)
- `search`: Full-text search across name, company, occupation, email

This allows adding thousands of contacts in a single request efficiently.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif, BulkContactFilter
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.bulk_add_campaign_contacts(
    campaign_id="campaignId",
    filter=BulkContactFilter(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**filter:** `BulkContactFilter` — Filter criteria to select which contacts to add
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">bulk_remove_campaign_contacts</a>(...) -> BulkRemoveContactsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Bulk remove contacts from a campaign using the same filter criteria as bulk add.

Contacts that already have a call record, or that are sitting in an active
queue slot, are never removed — the response reports `matched` and `removed`
separately so a partial removal is visible rather than silent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif, BulkContactFilter
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.bulk_remove_campaign_contacts(
    campaign_id="campaignId",
    filter=BulkContactFilter(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**filter:** `BulkContactFilter` — Filter criteria to select which contacts to remove
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">skip_campaign_contact</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Mark a campaign contact as skipped (e.g., DNC, opt-out, manual skip).
The contact will be excluded from future claiming and calling.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.skip_campaign_contact(
    campaign_id="campaignId",
    contact_id="contactId",
    reason="manual",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**contact_id:** `str` — Campaign contact ID
    
</dd>
</dl>

<dl>
<dd>

**reason:** `str` — Reason for skipping (e.g. "manual", "opt_out", "dnc_list")
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">pause_campaign</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Initiates the draining process for a running campaign:
- Status changes to Draining (stops feeding new contacts to queue)
- Active calls are allowed to complete naturally
- When active_calls_count reaches 0, status transitions to Paused
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.pause_campaign(
    campaign_id="campaignId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">restart_campaign</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Restarts a campaign for non-called contacts. Resets failed/pending/not-called
contacts back to pending and starts the campaign from Paused/Completed/Cancelled state.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.restart_campaign(
    campaign_id="campaignId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">resume_campaign</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resumes a paused campaign, transitioning it back to Running state.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.resume_campaign(
    campaign_id="campaignId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.campaigns.<a href="src/talkif/campaigns/client.py">start_campaign</a>(...)</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.campaigns.start_campaign(
    campaign_id="campaignId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Analytics
<details><summary><code>client.analytics.<a href="src/talkif/analytics/client.py">get_campaign_analytics</a>(...) -> CampaignAnalyticsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get deep analytics for a single campaign.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.analytics.get_campaign_analytics(
    campaign_id="campaignId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**campaign_id:** `str` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analytics.<a href="src/talkif/analytics/client.py">get_flow_stats</a>(...) -> FlowStatsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get statistics for a specific flow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.analytics.get_flow_stats(
    flow_id="flowId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**period:** `typing.Optional[TimePeriod]` — Time period
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[str]` — Start date for custom period
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — End date for custom period
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Contacts
<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">list_contacts</a>(...) -> ContactListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.list_contacts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return (1-100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Search by name, phone, or email
    
</dd>
</dl>

<dl>
<dd>

**tag:** `typing.Optional[str]` — Filter by single tag (deprecated, use tags)
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[str]` — Comma-separated tags to filter by
    
</dd>
</dl>

<dl>
<dd>

**tag_mode:** `typing.Optional[str]` — Tag match mode: 'any' (OR) or 'all' (AND)
    
</dd>
</dl>

<dl>
<dd>

**company:** `typing.Optional[str]` — Filter by company
    
</dd>
</dl>

<dl>
<dd>

**include_deleted:** `typing.Optional[bool]` — Include soft-deleted contacts
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[ContactSortField]` — Field to sort by: name, createdAt (default) or lastContactedAt
    
</dd>
</dl>

<dl>
<dd>

**sort_direction:** `typing.Optional[SortDirection]` — Sort direction: asc or desc (default desc)
    
</dd>
</dl>

<dl>
<dd>

**last_contacted_after:** `typing.Optional[str]` — Only contacts last called at or after this time (ISO 8601); never-called contacts are excluded
    
</dd>
</dl>

<dl>
<dd>

**last_contacted_before:** `typing.Optional[str]` — Only contacts last called at or before this time (ISO 8601); never-called contacts are excluded
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">create_contact</a>(...) -> Contact</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.create_contact(
    name="Jane Smith",
    primary_phone="+15551234567",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateContactRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">export_contacts</a>(...)</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.export_contacts(
    format="format",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `str` — Export format: csv, json, or vcf
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">import_contacts</a>(...) -> ImportResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.import_contacts(
    file_content="Sm9obiBEb2UsKzE1NTUxMjM0NTY3",
    format="vcf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ImportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">preview_import</a>(...) -> ImportResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Parses and validates an import exactly like `POST /api/v1/contacts/import`
and reports what would be created, updated or skipped, without saving
anything.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.preview_import(
    file_content="Sm9obiBEb2UsKzE1NTUxMjM0NTY3",
    format="vcf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ImportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">search_by_phone</a>(...) -> ContactSearchResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.search_by_phone(
    phone="phone",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**phone:** `str` — Phone number to search (E.164 format)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">list_tags</a>() -> TagsListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.list_tags()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">get_contact</a>(...) -> Contact</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.get_contact(
    contact_id="contactId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contact_id:** `str` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">update_contact</a>(...) -> Contact</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.update_contact(
    contact_id="contactId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contact_id:** `str` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**address:** `typing.Optional[ContactAddress]` 
    
</dd>
</dl>

<dl>
<dd>

**company:** `typing.Optional[str]` — Company or organization name. An empty string clears it
    
</dd>
</dl>

<dl>
<dd>

**email:** `typing.Optional[str]` — Email address. An empty string clears it
    
</dd>
</dl>

<dl>
<dd>

**interests:** `typing.Optional[typing.List[str]]` — Contact interests or topics (max 50)
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — BCP 47 language code (2-10 characters)
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Full name of the contact (1-255 characters)
    
</dd>
</dl>

<dl>
<dd>

**notes:** `typing.Optional[str]` — Free-text notes (max 5000 characters). Replaces the stored notes; an empty string clears them
    
</dd>
</dl>

<dl>
<dd>

**occupation:** `typing.Optional[str]` — Job title or occupation. An empty string clears it
    
</dd>
</dl>

<dl>
<dd>

**primary_phone:** `typing.Optional[str]` — Primary phone number in E.164 format
    
</dd>
</dl>

<dl>
<dd>

**secondary_phones:** `typing.Optional[typing.List[str]]` — Additional phone numbers in E.164 format (max 10)
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — Tags for categorization (max 50)
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `typing.Optional[str]` — IANA timezone identifier. An empty string clears it
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">delete_contact</a>(...)</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.delete_contact(
    contact_id="contactId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contact_id:** `str` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">get_contact_calls</a>(...) -> CallListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.get_contact_calls(
    contact_id="contactId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contact_id:** `str` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max calls (1-100, default 20)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Pagination offset
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">restore_contact</a>(...) -> Contact</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.restore_contact(
    contact_id="contactId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contact_id:** `str` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">add_tags</a>(...) -> Contact</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.add_tags(
    contact_id="contactId",
    tags=[
        "vip",
        "priority"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contact_id:** `str` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.List[str]` — Tags to add to the contact (1-50 tags)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.<a href="src/talkif/contacts/client.py">remove_tags</a>(...) -> Contact</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.contacts.remove_tags(
    contact_id="contactId",
    tags=[
        "vip"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contact_id:** `str` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.List[str]` — Tags to remove from the contact (1-50 tags)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Do Not Call
<details><summary><code>client.do_not_call.<a href="src/talkif/do_not_call/client.py">list_dnc_entries</a>(...) -> DncListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List DNC entries for an account with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.do_not_call.list_dnc_entries()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return (default: 20)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Filter by phone number (partial match)
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[str]` — Filter by source (exact match)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.do_not_call.<a href="src/talkif/do_not_call/client.py">add_dnc_entry</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Add a phone number to the DNC list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.do_not_call.add_dnc_entry(
    phone_number="+15551234567",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**phone_number:** `str` — Phone number in E.164 format
    
</dd>
</dl>

<dl>
<dd>

**reason:** `typing.Optional[str]` — Human-readable reason for adding to DNC list (max 500 characters)
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[DncSource]` — How this DNC entry was created (default: manual)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.do_not_call.<a href="src/talkif/do_not_call/client.py">bulk_import_dnc</a>(...) -> BulkDncImportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Bulk import phone numbers to the DNC list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.do_not_call.bulk_import_dnc(
    phone_numbers=[
        "+15551234567",
        "+15559876543"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**phone_numbers:** `typing.List[str]` — Phone numbers in E.164 format (1-10,000 numbers per request)
    
</dd>
</dl>

<dl>
<dd>

**reason:** `typing.Optional[str]` — Human-readable reason applied to all entries (max 500 characters)
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[DncSource]` — How these DNC entries were created (default: bulk_import)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.do_not_call.<a href="src/talkif/do_not_call/client.py">check_dnc_status</a>(...) -> CheckDncResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Check if phone numbers are on the DNC list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.do_not_call.check_dnc_status(
    phone_numbers=[
        "+15551234567",
        "+15559876543"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**phone_numbers:** `typing.List[str]` — Phone numbers to check in E.164 format (1-100 numbers per request)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.do_not_call.<a href="src/talkif/do_not_call/client.py">remove_dnc_entry</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a phone number from the DNC list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.do_not_call.remove_dnc_entry(
    phone_number="phoneNumber",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**phone_number:** `str` — Phone number to remove (URL-encoded E.164)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Errors
<details><summary><code>client.errors.<a href="src/talkif/errors/client.py">error_catalog</a>() -> ErrorCatalogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all API error codes and field validation codes with descriptions, HTTP status codes, and categories. Needs no sign-in.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.errors.error_catalog()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Flow Functions
<details><summary><code>client.flow_functions.<a href="src/talkif/flow_functions/client.py">list_flow_functions</a>(...) -> FlowFunctionListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/flow-functions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flow_functions.list_flow_functions()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Page size
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Page offset
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flow_functions.<a href="src/talkif/flow_functions/client.py">create_flow_function</a>(...) -> FlowFunctionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/flow-functions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif, RequestSchema
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flow_functions.create_flow_function(
    description="Create a new customer order",
    name="create_order",
    request=RequestSchema(
        method="POST",
        url="https://api.example.com/orders/{orderId}",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**description:** `str` — Description of what the function does (1-1000 characters)
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — Display name (1-255 characters)
    
</dd>
</dl>

<dl>
<dd>

**request:** `RequestSchema` 

Structured HTTP request: method, url, pathParams, queryParams, body.
See [`RequestSchema`] for shape.
    
</dd>
</dl>

<dl>
<dd>

**param_bindings:** `typing.Optional[typing.Dict[str, typing.Any]]` 

Per-parameter source bindings keyed by flat param name. Optional —
defaults to empty `{}` (all parameters are LLM-extracted). Keys must
match a property name in `request.pathParams`, `request.queryParams`,
or `request.body`. Values:
- `{ "source": "llm" }` — LLM extracts from conversation
- `{ "source": "call_context", "contextKey": "caller.contact_id", "onNull": "reject" }`
- `{ "source": "static", "value": "2026-01" }`
    
</dd>
</dl>

<dl>
<dd>

**timeout_ms:** `typing.Optional[int]` — Timeout in milliseconds (100-30000)
    
</dd>
</dl>

<dl>
<dd>

**webhook_headers:** `typing.Optional[typing.Dict[str, typing.Any]]` — Headers to send with the webhook (encrypted at rest). Write-only.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flow_functions.<a href="src/talkif/flow_functions/client.py">get_flow_function</a>(...) -> FlowFunctionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/flow-functions/{id}
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flow_functions.get_flow_function(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flow_functions.<a href="src/talkif/flow_functions/client.py">update_flow_function</a>(...) -> FlowFunctionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

PUT /api/v1/flow-functions/{id}
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flow_functions.update_flow_function(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Updated description (1-1000 characters)
    
</dd>
</dl>

<dl>
<dd>

**is_active:** `typing.Optional[bool]` — Updated active status
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Updated display name (1-255 characters)
    
</dd>
</dl>

<dl>
<dd>

**param_bindings:** `typing.Optional[typing.Dict[str, typing.Any]]` 

Updated per-parameter bindings. Omit to keep existing; `{}` to clear to
all-LLM behavior; object to replace.
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Optional[RequestSchema]` 
    
</dd>
</dl>

<dl>
<dd>

**timeout_ms:** `typing.Optional[int]` — Updated timeout in milliseconds (100-30000)
    
</dd>
</dl>

<dl>
<dd>

**webhook_headers:** `typing.Optional[typing.Dict[str, typing.Any]]` — Updated headers (encrypted at rest). Pass null to clear, omit to keep existing.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flow_functions.<a href="src/talkif/flow_functions/client.py">delete_flow_function</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

DELETE /api/v1/flow-functions/{id}
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flow_functions.delete_flow_function(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Flow Templates
<details><summary><code>client.flow_templates.<a href="src/talkif/flow_templates/client.py">list_system_templates</a>(...) -> FlowTemplateListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the ready-made voice agent templates every account can start from, in display order, a page at a time: name, slug, description, category, tags and the flow definition. Needs no sign-in.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flow_templates.list_system_templates()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**category:** `typing.Optional[str]` — Filter by category
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Page size
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Page offset
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flow_templates.<a href="src/talkif/flow_templates/client.py">list_account_templates</a>(...) -> FlowTemplateListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the templates saved in this account (system templates are listed
by `GET /api/v1/flow-templates`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flow_templates.list_account_templates()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**category:** `typing.Optional[str]` — Filter by category
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Page size
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Page offset
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flow_templates.<a href="src/talkif/flow_templates/client.py">delete_account_template</a>(...) -> TemplateDeletedResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a template saved in this account. Flows created from it are not
affected.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flow_templates.delete_account_template(
    template_id="templateId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**template_id:** `str` — Template ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flow_templates.<a href="src/talkif/flow_templates/client.py">get_flow_template</a>(...) -> FlowTemplate</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one ready-made voice agent template by its slug, with its flow definition. Needs no sign-in.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flow_templates.get_flow_template(
    slug="slug",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**slug:** `str` — Template slug
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flow_templates.<a href="src/talkif/flow_templates/client.py">instantiate_template</a>(...) -> typing.Dict[str, typing.Any]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/flows/from-template/:templateSlug
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flow_templates.instantiate_template(
    template_slug="templateSlug",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**template_slug:** `str` — Template slug
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Optional description override
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Optional name override (defaults to template name)
    
</dd>
</dl>

<dl>
<dd>

**variables:** `typing.Optional[typing.Dict[str, typing.Any]]` — Variable replacements for template placeholders
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flow_templates.<a href="src/talkif/flow_templates/client.py">save_flow_as_template</a>(...) -> FlowTemplate</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Saves the flow's current definition as a template private to this account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flow_templates.save_flow_as_template(
    flow_id="flowId",
    category="support",
    name="My Custom Support Flow",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**category:** `str` — Template category
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — Template name
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Brief description of the template
    
</dd>
</dl>

<dl>
<dd>

**icon:** `typing.Optional[str]` — Icon identifier or emoji for display
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — Searchable tags for the template
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Flows
<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">list_flows</a>(...) -> FlowListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/flows

Returns lightweight flow list with connected phones.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.list_flows()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return (1-100, default 20)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip (default 0)
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Case-insensitive text matched against the flow's name, description and tags (max 100 characters)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">create_flow</a>(...) -> FlowDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/flows

Definition is optional — omit to create an empty draft for the builder UI,
or provide it to create a flow with initial content.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.create_flow(
    name="Appointment Reminder",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — Display name of the flow (1-255 characters)
    
</dd>
</dl>

<dl>
<dd>

**analysis_instructions:** `typing.Optional[str]` — Custom analysis instructions appended to the base analysis prompt
    
</dd>
</dl>

<dl>
<dd>

**analysis_override:** `typing.Optional[str]` — Call analysis behavior override: "use_account_default", "enabled", or "disabled"
    
</dd>
</dl>

<dl>
<dd>

**definition:** `typing.Optional[FlowDefinition]` 
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Description of the flow's purpose (max 1000 characters)
    
</dd>
</dl>

<dl>
<dd>

**layout:** `typing.Optional[typing.Dict[str, typing.Any]]` 

Visual builder layout (node positions, viewport). Opaque to the API.
When present it is stored as-is; when omitted, a default layout is
generated from the definition.
    
</dd>
</dl>

<dl>
<dd>

**max_call_duration:** `typing.Optional[MaxCallDurationSettings]` 
    
</dd>
</dl>

<dl>
<dd>

**recording_override:** `typing.Optional[str]` — Recording behavior override: "use_account_default", "enabled", or "disabled"
    
</dd>
</dl>

<dl>
<dd>

**user_idle:** `typing.Optional[UserIdleSettings]` 
    
</dd>
</dl>

<dl>
<dd>

**voicemail_enabled:** `typing.Optional[bool]` — Enable voicemail detection for this flow (outbound Twilio calls only)
    
</dd>
</dl>

<dl>
<dd>

**voicemail_message:** `typing.Optional[str]` — Static voicemail message spoken verbatim (skips the composer LLM call)
    
</dd>
</dl>

<dl>
<dd>

**voicemail_message_prompt:** `typing.Optional[str]` — Instruction for composing the voicemail message (ignored if message is set)
    
</dd>
</dl>

<dl>
<dd>

**voicemail_response_delay_secs:** `typing.Optional[float]` — Seconds to wait after the callee stops speaking before leaving the message
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">list_published_flows</a>(...) -> FlowListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns only the account's published flows (the ones a phone number or
call can use), with their connected phone numbers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.list_published_flows()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return (1-100, default 20)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip (default 0)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">get_flow</a>(...) -> FlowDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/flows/:flowId

Returns full flow details including definition, layout, and connected phones.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.get_flow(
    flow_id="flowId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">update_flow</a>(...) -> FlowDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

PUT /api/v1/flows/:flowId
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.update_flow(
    flow_id="flowId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**analysis_instructions:** `typing.Optional[str]` — Custom analysis instructions appended to the base analysis prompt
    
</dd>
</dl>

<dl>
<dd>

**analysis_override:** `typing.Optional[str]` — Call analysis behavior override: "use_account_default", "enabled", or "disabled"
    
</dd>
</dl>

<dl>
<dd>

**definition:** `typing.Optional[FlowDefinition]` 
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Updated description (max 1000 characters)
    
</dd>
</dl>

<dl>
<dd>

**expected_updated_at:** `typing.Optional[datetime.datetime]` 

Save only if the flow has not changed since you read it: send the
`updatedAt` from your last read. If anyone saved in between, the update
is rejected with 409 `flow_version_conflict` and nothing changes.
Compared to the millisecond. Omit to save unconditionally.
    
</dd>
</dl>

<dl>
<dd>

**layout:** `typing.Optional[typing.Dict[str, typing.Any]]` — Visual builder layout. Opaque to the API; stored and returned as-is.
    
</dd>
</dl>

<dl>
<dd>

**max_call_duration:** `typing.Optional[MaxCallDurationSettings]` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Updated display name (1-255 characters)
    
</dd>
</dl>

<dl>
<dd>

**post_call_notifications:** `typing.Optional[PostCallNotifications]` 
    
</dd>
</dl>

<dl>
<dd>

**recording_override:** `typing.Optional[str]` — Recording behavior override: "use_account_default", "enabled", or "disabled"
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — Updated tags for filtering and organization (max 10)
    
</dd>
</dl>

<dl>
<dd>

**transcribe_after_transfer:** `typing.Optional[bool]` — Transcribe the rest of a transferred call from the call recording after the agent leaves (off by default; needs recording on; billed per started minute of that audio at the speech-to-text rate)
    
</dd>
</dl>

<dl>
<dd>

**user_idle:** `typing.Optional[UserIdleSettings]` 
    
</dd>
</dl>

<dl>
<dd>

**voicemail_enabled:** `typing.Optional[bool]` — Enable voicemail detection for this flow (outbound Twilio calls only)
    
</dd>
</dl>

<dl>
<dd>

**voicemail_message:** `typing.Optional[str]` — Static voicemail message spoken verbatim (skips the composer LLM call)
    
</dd>
</dl>

<dl>
<dd>

**voicemail_message_prompt:** `typing.Optional[str]` — Instruction for composing the voicemail message (ignored if message is set)
    
</dd>
</dl>

<dl>
<dd>

**voicemail_response_delay_secs:** `typing.Optional[float]` — Seconds to wait after the callee stops speaking before leaving the message
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">delete_flow</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

DELETE /api/v1/flows/:flowId

Returns 204 No Content on success.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.delete_flow(
    flow_id="flowId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">duplicate_flow</a>(...) -> FlowDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a copy of the flow as a new draft. The copy has no connected
phone numbers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.duplicate_flow(
    flow_id="flowId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">publish_flow</a>(...) -> PublishFlowResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/flows/:flowId/publish
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.publish_flow(
    flow_id="flowId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**expected_version:** `typing.Optional[str]` — Expected current version for optimistic locking (rejects with 409 if stale)
    
</dd>
</dl>

<dl>
<dd>

**notes:** `typing.Optional[str]` — Changelog notes describing what changed in this version (max 1000 characters)
    
</dd>
</dl>

<dl>
<dd>

**version:** `typing.Optional[str]` — Explicit version override in X.Y.Z format (auto-increments patch if omitted)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">rollback_flow</a>(...) -> RollbackResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/flows/:flowId/rollback/:version
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.rollback_flow(
    flow_id="flowId",
    version="version",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**version:** `str` — Version to rollback to
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">change_status</a>(...) -> FlowDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Moves the flow to another lifecycle status (for example archiving it).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.change_status(
    flow_id="flowId",
    status="DRAFT",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**status:** `FlowStatus` — Target status to transition the flow to
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">update_tags</a>(...) -> FlowDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the flow's tags with the given list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.update_tags(
    flow_id="flowId",
    tags=[
        "healthcare",
        "scheduling"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.List[str]` — List of tags to assign to the flow (max 10, replaces existing tags)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">validate_flow</a>(...) -> ValidationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/flows/:flowId/validate
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.validate_flow(
    flow_id="flowId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/talkif/flows/client.py">get_flow_version</a>(...) -> FlowVersionDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/flows/:flowId/versions/:version
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.flows.get_flow_version(
    flow_id="flowId",
    version="version",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**flow_id:** `str` — Flow ID
    
</dd>
</dl>

<dl>
<dd>

**version:** `str` — Version string
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AI Models
<details><summary><code>client.ai_models.<a href="src/talkif/ai_models/client.py">list_providers_public</a>(...) -> FlowProvidersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns every text-to-speech, speech-to-text and language model provider with its models and their prices, optionally for one use case. Needs no sign-in.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.ai_models.list_providers_public()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**use_case:** `typing.Optional[str]` — Filter by use case
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ai_models.<a href="src/talkif/ai_models/client.py">list_tts_voices</a>(...) -> VoicesDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/models/tts/voices

When any of gender, age, language, accent, or sort are present, routes to
the ElevenLabs /v1/shared-voices endpoint (rich filtering, offset pagination).
Otherwise routes to /v2/voices (simpler, cursor pagination).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.ai_models.list_tts_voices()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — Page size (max 100, default 50)
    
</dd>
</dl>

<dl>
<dd>

**next_page_token:** `typing.Optional[str]` — Pagination token for next page
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Search term
    
</dd>
</dl>

<dl>
<dd>

**voice_type:** `typing.Optional[str]` — Voice type filter (v2 API)
    
</dd>
</dl>

<dl>
<dd>

**category:** `typing.Optional[str]` — Category filter
    
</dd>
</dl>

<dl>
<dd>

**gender:** `typing.Optional[str]` — Gender filter (male, female, neutral) — shared-voices API
    
</dd>
</dl>

<dl>
<dd>

**age:** `typing.Optional[str]` — Age group filter (young, middle_aged, old) — shared-voices API
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — Language filter (ISO code) — shared-voices API
    
</dd>
</dl>

<dl>
<dd>

**accent:** `typing.Optional[str]` — Accent filter — shared-voices API
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[str]` — Sort order (trending, latest, most_users) — shared-voices API
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — 0-based page offset — shared-voices API
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ai_models.<a href="src/talkif/ai_models/client.py">list_default_tts_voices</a>() -> VoicesDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns up to 100 premade ElevenLabs voices that every account can use
without adding them first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.ai_models.list_default_tts_voices()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Phone Numbers
<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">list_phone_numbers</a>(...) -> PhoneNumberListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/phone/numbers
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.list_phone_numbers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">get_owned_numbers</a>(...) -> PhoneNumberListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the account's active and pending phone numbers (released numbers
are excluded), with their connected flows.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.get_owned_numbers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">list_available_numbers</a>(...) -> AvailableNumbersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/phone/numbers/twilio/available

Query Parameters:
- `providerId` (required): Provider ID
- `countryCode` (required): ISO country code (e.g., "US", "GB")
- `numberType` (optional): "local", "toll_free", or "mobile" (default: "local")
- `areaCode` (optional): Area code filter (US/Canada only)
- `contains` (optional): Pattern to match (supports wildcards: *, %)
- `inPostalCode` (optional): Filter by postal/ZIP code
- `inRegion` (optional): Filter by state/region
- `inRateCenter` (optional): Filter by rate center
- `inLata` (optional): Filter by LATA
- `inLocality` (optional): Filter by city
- `nearNumber` (optional): Find numbers near this phone number
- `nearLatLong` (optional): Find numbers near lat,long
- `distance` (optional): Radius in miles (default: 25, max: 500)
- `smsEnabled` (optional): Filter SMS-capable numbers
- `mmsEnabled` (optional): Filter MMS-capable numbers
- `voiceEnabled` (optional): Filter voice-capable numbers
- `faxEnabled` (optional): Filter fax-capable numbers
- `beta` (optional): Filter beta numbers
- `excludeAllAddressRequired` (optional): Exclude numbers requiring any address
- `excludeLocalAddressRequired` (optional): Exclude numbers requiring local address
- `excludeForeignAddressRequired` (optional): Exclude numbers requiring foreign address
- `limit` (optional): Max results (default: 20, max: 1000)
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.list_available_numbers(
    provider_id="providerId",
    country_code="countryCode",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider_id:** `str` — Provider ID (required)
    
</dd>
</dl>

<dl>
<dd>

**country_code:** `str` — ISO country code (required, e.g. "US", "GB", "CA")
    
</dd>
</dl>

<dl>
<dd>

**number_type:** `typing.Optional[str]` — Number type: "local", "toll_free", or "mobile" (default: "local")
    
</dd>
</dl>

<dl>
<dd>

**area_code:** `typing.Optional[str]` — Area code filter (US/Canada only)
    
</dd>
</dl>

<dl>
<dd>

**contains:** `typing.Optional[str]` — Pattern to match in the phone number (supports wildcards: *, %)
    
</dd>
</dl>

<dl>
<dd>

**in_postal_code:** `typing.Optional[str]` — Filter by postal/ZIP code (US/Canada only)
    
</dd>
</dl>

<dl>
<dd>

**in_region:** `typing.Optional[str]` — Filter by state/region (US/Canada only)
    
</dd>
</dl>

<dl>
<dd>

**in_rate_center:** `typing.Optional[str]` — Filter by rate center (US/Canada only, requires in_lata)
    
</dd>
</dl>

<dl>
<dd>

**in_lata:** `typing.Optional[str]` — Filter by LATA (US/Canada only)
    
</dd>
</dl>

<dl>
<dd>

**in_locality:** `typing.Optional[str]` — Filter by locality/city
    
</dd>
</dl>

<dl>
<dd>

**near_number:** `typing.Optional[str]` — Find numbers geographically close to this phone number
    
</dd>
</dl>

<dl>
<dd>

**near_lat_long:** `typing.Optional[str]` — Find numbers near lat,long (e.g. "37.7749,-122.4194")
    
</dd>
</dl>

<dl>
<dd>

**distance:** `typing.Optional[int]` — Distance radius in miles for geographic searches (default: 25, max: 500)
    
</dd>
</dl>

<dl>
<dd>

**sms_enabled:** `typing.Optional[bool]` — Filter for SMS-capable numbers
    
</dd>
</dl>

<dl>
<dd>

**mms_enabled:** `typing.Optional[bool]` — Filter for MMS-capable numbers
    
</dd>
</dl>

<dl>
<dd>

**voice_enabled:** `typing.Optional[bool]` — Filter for voice-capable numbers
    
</dd>
</dl>

<dl>
<dd>

**fax_enabled:** `typing.Optional[bool]` — Filter for fax-capable numbers
    
</dd>
</dl>

<dl>
<dd>

**beta:** `typing.Optional[bool]` — Filter for beta numbers (new to Twilio)
    
</dd>
</dl>

<dl>
<dd>

**exclude_all_address_required:** `typing.Optional[bool]` — Exclude numbers that require any address
    
</dd>
</dl>

<dl>
<dd>

**exclude_local_address_required:** `typing.Optional[bool]` — Exclude numbers that require a local address
    
</dd>
</dl>

<dl>
<dd>

**exclude_foreign_address_required:** `typing.Optional[bool]` — Exclude numbers that require a foreign address
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of results (default: 20, max: 1000)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">list_available_countries</a>(...) -> AvailableCountriesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.list_available_countries(
    provider_id="providerId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider_id:** `str` — Provider ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">get_pricing</a>(...) -> PhoneNumberPricing</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.get_pricing(
    provider_id="providerId",
    country_code="countryCode",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider_id:** `str` — Provider ID
    
</dd>
</dl>

<dl>
<dd>

**country_code:** `str` — ISO country code
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">purchase_phone_number</a>(...) -> PhoneNumberResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

An account can hold a limited number of rented phone numbers
(`phone_number_limit_reached`, higher once the account has made a payment)
and buy only a few per 24 hours (`phone_purchase_rate_limited`). Trial and
other free credit pays for numbers only after the first payment, except one
number in a plan's free first month.

Buying needs the account owner signed in to the dashboard: an API key gets
`api_key_not_allowed`.

POST /api/v1/phone/numbers/twilio/purchase
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.purchase_phone_number(
    phone_number="+15551234567",
    provider_id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**phone_number:** `str` — Phone number to purchase in E.164 format
    
</dd>
</dl>

<dl>
<dd>

**provider_id:** `str` — ID of the provider to purchase through
    
</dd>
</dl>

<dl>
<dd>

**friendly_name:** `typing.Optional[str]` — Optional friendly name for the number
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">get_phone_number</a>(...) -> PhoneNumberResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/phone/numbers/:id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.get_phone_number(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Phone number ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">update_phone_number</a>(...) -> PhoneNumberResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

PUT /api/v1/phone/numbers/:id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.update_phone_number(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Phone number ID
    
</dd>
</dl>

<dl>
<dd>

**friendly_name:** `typing.Optional[str]` — Updated friendly name for the number
    
</dd>
</dl>

<dl>
<dd>

**recording_override:** `typing.Optional[str]` — Recording override setting (e.g. "do-not-record", "record-from-answer")
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">release_phone_number</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

DELETE /api/v1/phone/numbers/:id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.release_phone_number(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Phone number ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">get_phone_number_usage</a>(...) -> PhoneNumberUsage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the flow that answers inbound calls to the number, the Meta lead
form mappings that use it as caller ID, and the unfinished campaigns and
call schedules that dial from it. `canRelease` is `false` while a Meta lead
form mapping uses the number: delete those mappings or point them at another
number before releasing it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.get_phone_number_usage(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Phone number ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">connect_flow</a>(...) -> PhoneNumberResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

PATCH /api/v1/phone/numbers/:phoneNumberId/connect-flow
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.connect_flow(
    phone_number_id="phoneNumberId",
    flow_id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**phone_number_id:** `str` — Phone number ID
    
</dd>
</dl>

<dl>
<dd>

**flow_id:** `str` — ID of the flow to connect to this phone number
    
</dd>
</dl>

<dl>
<dd>

**flow_version:** `typing.Optional[str]` — Optional specific flow version to use
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_numbers.<a href="src/talkif/phone_numbers/client.py">disconnect_flow</a>(...) -> PhoneNumberResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

PATCH /api/v1/phone/numbers/:phoneNumberId/disconnect-flow
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_numbers.disconnect_flow(
    phone_number_id="phoneNumberId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**phone_number_id:** `str` — Phone number ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Phone Providers
<details><summary><code>client.phone_providers.<a href="src/talkif/phone_providers/client.py">list_phone_providers</a>(...) -> PhoneProviderListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/phone/providers
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_providers.list_phone_providers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.phone_providers.<a href="src/talkif/phone_providers/client.py">get_provider</a>(...) -> PhoneProviderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/phone/providers/:id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.phone_providers.get_provider(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Provider ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## PublicCalls
<details><summary><code>client.public_calls.<a href="src/talkif/public_calls/client.py">create_call</a>() -> PublicCreateCallResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/public/calls
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.public_calls.create_call()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.public_calls.<a href="src/talkif/public_calls/client.py">get_ice_servers</a>() -> IceServersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The STUN and TURN servers of the session's call, with credentials valid
for the call's maximum duration. Every request for the same call returns
the same servers (with the time they have left); the create-call response
carries them as well. A request sent while the call is still being created
waits a few seconds for it. A session without a live call gets `conflict`.

GET /api/v1/public/calls/ice-servers
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.public_calls.get_ice_servers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.public_calls.<a href="src/talkif/public_calls/client.py">create_session</a>(...) -> CreatePublicSessionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/public/calls/session
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.public_calls.create_session(
    publishable_key="pk_live_AbCdEf123456",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**publishable_key:** `str` — Publishable key from the flow's public-access config
    
</dd>
</dl>

<dl>
<dd>

**turnstile_token:** `typing.Optional[str]` — Cloudflare Turnstile token (required once the bot gate is active)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.public_calls.<a href="src/talkif/public_calls/client.py">get_call_status</a>(...) -> PublicCallStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET /api/v1/public/calls/{callId}
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.public_calls.get_call_status(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.public_calls.<a href="src/talkif/public_calls/client.py">end_call</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/public/calls/{callId}/end
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.public_calls.end_call(
    call_id="callId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.public_calls.<a href="src/talkif/public_calls/client.py">relay_offer</a>(...) -> PublicOfferResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST /api/v1/public/calls/{callId}/offer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.public_calls.relay_offer(
    call_id="callId",
    sdp="v=0\r\no=- 0 0 IN IP4 127.0.0.1\r\n...",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**call_id:** `str` — Call ID
    
</dd>
</dl>

<dl>
<dd>

**request:** `WebRtcOfferRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Schedules
<details><summary><code>client.schedules.<a href="src/talkif/schedules/client.py">list_schedules</a>(...) -> ScheduleListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.schedules.list_schedules()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**status:** `typing.Optional[ScheduleStatus]` — Filter by status
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Max items to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Items to skip
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schedules.<a href="src/talkif/schedules/client.py">create_schedule</a>(...) -> ScheduleResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.schedules.create_schedule(
    contact_id="550e8400-e29b-41d4-a716-446655440000",
    flow_id="550e8400-e29b-41d4-a716-446655440000",
    frequency="once",
    from_phone_number="+15551234567",
    name="Daily Follow-up Call",
    provider_id="550e8400-e29b-41d4-a716-446655440000",
    schedule_time="09:00",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contact_id:** `str` — Contact to call on each schedule execution
    
</dd>
</dl>

<dl>
<dd>

**flow_id:** `str` — Flow (conversation script) to use for the call
    
</dd>
</dl>

<dl>
<dd>

**frequency:** `ScheduleFrequency` — How often the schedule should repeat
    
</dd>
</dl>

<dl>
<dd>

**from_phone_number:** `str` — Caller ID phone number in E.164 format
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — Human-readable name for the schedule
    
</dd>
</dl>

<dl>
<dd>

**provider_id:** `str` — VoIP provider to route the call through
    
</dd>
</dl>

<dl>
<dd>

**schedule_time:** `str` — Time of day to execute in HH:MM or HH:MM:SS format
    
</dd>
</dl>

<dl>
<dd>

**cron_expression:** `typing.Optional[str]` — Custom cron expression, required when frequency is `custom_cron`
    
</dd>
</dl>

<dl>
<dd>

**day_of_month:** `typing.Optional[int]` — Day of month to run on (1-28), used with `monthly` frequency
    
</dd>
</dl>

<dl>
<dd>

**days_of_week:** `typing.Optional[typing.List[int]]` — Days of week to run on (1=Monday through 7=Sunday), used with `weekly` frequency
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.date]` — Date after which the schedule will not execute
    
</dd>
</dl>

<dl>
<dd>

**max_retries:** `typing.Optional[int]` — Maximum number of retry attempts per execution (0-10)
    
</dd>
</dl>

<dl>
<dd>

**max_runs:** `typing.Optional[int]` — Maximum number of executions before auto-completing
    
</dd>
</dl>

<dl>
<dd>

**retry_delay_minutes:** `typing.Optional[int]` — Minutes to wait before retrying a failed call (1-1440)
    
</dd>
</dl>

<dl>
<dd>

**retry_on_failure:** `typing.Optional[bool]` — Whether to retry the call if it fails
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schedules.<a href="src/talkif/schedules/client.py">get_schedule</a>(...) -> ScheduleResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.schedules.get_schedule(
    schedule_id="scheduleId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**schedule_id:** `str` — Schedule ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schedules.<a href="src/talkif/schedules/client.py">update_schedule</a>(...) -> ScheduleResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.schedules.update_schedule(
    schedule_id="scheduleId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**schedule_id:** `str` — Schedule ID
    
</dd>
</dl>

<dl>
<dd>

**cron_expression:** `typing.Optional[str]` — Custom cron expression, required when frequency is `custom_cron`
    
</dd>
</dl>

<dl>
<dd>

**day_of_month:** `typing.Optional[int]` — Day of month to run on (1-28)
    
</dd>
</dl>

<dl>
<dd>

**days_of_week:** `typing.Optional[typing.List[int]]` — Days of week to run on (1=Monday through 7=Sunday)
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.date]` — Date after which the schedule will not execute
    
</dd>
</dl>

<dl>
<dd>

**frequency:** `typing.Optional[ScheduleFrequency]` 
    
</dd>
</dl>

<dl>
<dd>

**max_retries:** `typing.Optional[int]` — Maximum number of retry attempts per execution (0-10)
    
</dd>
</dl>

<dl>
<dd>

**max_runs:** `typing.Optional[int]` — Maximum number of executions before auto-completing
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Human-readable name for the schedule
    
</dd>
</dl>

<dl>
<dd>

**retry_delay_minutes:** `typing.Optional[int]` — Minutes to wait before retrying a failed call (1-1440)
    
</dd>
</dl>

<dl>
<dd>

**retry_on_failure:** `typing.Optional[bool]` — Whether to retry the call if it fails
    
</dd>
</dl>

<dl>
<dd>

**schedule_time:** `typing.Optional[str]` — Time of day to execute in HH:MM or HH:MM:SS format
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schedules.<a href="src/talkif/schedules/client.py">delete_schedule</a>(...)</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.schedules.delete_schedule(
    schedule_id="scheduleId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**schedule_id:** `str` — Schedule ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schedules.<a href="src/talkif/schedules/client.py">pause_schedule</a>(...)</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.schedules.pause_schedule(
    schedule_id="scheduleId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**schedule_id:** `str` — Schedule ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schedules.<a href="src/talkif/schedules/client.py">resume_schedule</a>(...)</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.schedules.resume_schedule(
    schedule_id="scheduleId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**schedule_id:** `str` — Schedule ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Transfers
<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">list_groups</a>(...) -> DestinationGroupListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Destination groups are named sets of destinations that ring together as one
transfer target.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.list_groups()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Page size
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Page offset
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">create_group</a>(...) -> DestinationGroup</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A destination group is a named set of destinations that ring together as
one transfer target. With the `simultaneous` strategy every member rings at
once and the first to answer is connected.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif, DestinationGroupMember
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.create_group(
    members=[
        DestinationGroupMember(
            destination_id="destinationId",
        )
    ],
    name="Sales team",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**members:** `typing.List[DestinationGroupMember]` — 1–10 destinations of this account, in ring order.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — Display name, unique per account (1–100 characters).
    
</dd>
</dl>

<dl>
<dd>

**strategy:** `typing.Optional[str]` — `simultaneous` (default): ring every member at once, first to answer wins.
    
</dd>
</dl>

<dl>
<dd>

**total_timeout_secs:** `typing.Optional[int]` — Upper bound for the whole attempt, 5–60 seconds. Default 30.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">get_group</a>(...) -> DestinationGroup</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A named set of destinations that ring together as one transfer target.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.get_group(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Destination group ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">update_group</a>(...) -> DestinationGroup</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Omitted fields keep their value; `members` replaces the whole list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.update_group(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Destination group ID
    
</dd>
</dl>

<dl>
<dd>

**members:** `typing.Optional[typing.List[DestinationGroupMember]]` — Replaces the whole member list.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**strategy:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**total_timeout_secs:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">delete_group</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Refused with `in_use` while a published flow transfers to it; `meta.flows`
names them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.delete_group(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Destination group ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">list_destinations</a>(...) -> TransferDestinationListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Destinations are the places a flow's Transfer node can send a call: a phone
number, the people who are available for calls in the dashboard, or your
own app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.list_destinations()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Page size
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Page offset
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">create_destination</a>(...) -> TransferDestination</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A destination is somewhere a Transfer node can send a call: a phone number,
the people who are available for calls in the dashboard, or your own app
(`app`: offers arrive as signed `transfer.offer` webhooks; the response
carries the signing secret once, in `signingSecret`). Emergency,
special-service and premium-rate numbers are refused.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.create_destination(
    config={
        "key": "value"
    },
    kind="phone",
    name="Sales desk",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**config:** `typing.Dict[str, typing.Any]` 

Kind-specific settings. For `app`: `{ "url": "https://..." }`, the HTTPS endpoint that
receives signed `transfer.offer` webhooks; the signing secret is returned once, in the
create response. For `available_humans`: `{ "userIds": null }` (everyone
available) or `{ "userIds": ["<user id>", ...] }`, plus optional `"tags": ["sales", ...]`
to ring only members with any of those tags (team accounts); members are rung only
within their available hours. For `phone`: `{ "number": "+E164", "callerId": "did" | "caller",
"fromNumberId"?: "<id of one of your phone numbers>" }`. `fromNumberId` picks the number
that places the call; when omitted, the number the original call came in on is used.
    
</dd>
</dl>

<dl>
<dd>

**kind:** `str` 

Destination kind: `phone`, `available_humans` (the people who are
available for calls in the dashboard), or `app` (your own server)
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — Display name, unique per account (1–100 characters).
    
</dd>
</dl>

<dl>
<dd>

**enabled:** `typing.Optional[bool]` — Disabled destinations are skipped when a transfer rings. Default `true`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">get_destination</a>(...) -> TransferDestination</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One place a flow's Transfer node can send a call.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.get_destination(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Destination ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">update_destination</a>(...) -> TransferDestination</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The kind cannot change. Sending `config` replaces the whole settings object.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.update_destination(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Destination ID
    
</dd>
</dl>

<dl>
<dd>

**config:** `typing.Optional[typing.Dict[str, typing.Any]]` — Replaces the whole kind-specific settings object.
    
</dd>
</dl>

<dl>
<dd>

**enabled:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">delete_destination</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Refused with `in_use` while a destination group lists it or a published
flow transfers to it; `meta.groups` and `meta.flows` name them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.delete_destination(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Destination ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">list_deliveries</a>(...) -> TransferAppDeliveryListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The last 20 webhook deliveries (test sends and real offers), newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.list_deliveries(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Destination ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">rotate_secret</a>(...) -> TransferDestination</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the secret that signs `transfer.offer` webhooks and returns the new
one once, in `signingSecret`. For 24 hours, until `previousSecretExpiresAt`,
webhooks carry a second signature made with the previous secret
(`Talkif-Signature: t=…,v1=<new>,v1=<previous>`), so your server can switch
secrets without missing an offer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.rotate_secret(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Destination ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">test_destination</a>(...) -> TransferAppDeliveryResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a sample `transfer.offer` webhook (fake caller, `"test": true`),
signed like a real one, and reports how your server answered. Test offers
cannot be accepted. The delivery is logged. At most 5 test sends per
destination per minute and 30 per account per hour.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.test_destination(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Destination ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">list_member_tags</a>() -> MemberTagCatalogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every tag at least one member of your organization carries, with how many
members carry it. Use these in an `available_humans` destination's `tags`
to ring only that team. Empty on a personal account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.list_member_tags()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">list_members</a>() -> TransferMemberListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every member of your organization, with the tags and weekly available
hours that decide which transfers to people ring them. Tags and hours
belong to the organization: the same member has the same tags and hours
in every account of the organization. On a personal account the list is
empty.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.list_members()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">get_transfer_member_stats</a>(...) -> TransferMemberStatsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

How the people of your team handled transferred calls over a period: per
person and for the team, how many times a transfer rang them, how many
they answered, declined or missed, the median time to answer, and the
live calls they listened in on or took over. Every member of your
organization is listed, also without activity; anyone else rung in this
account during the period (for example someone who has left) follows,
without `memberId`. Days are UTC days.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.get_transfer_member_stats()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**period:** `typing.Optional[TransferStatsPeriod]` — `today`, `7d` or `30d` (default: `today`); days are UTC days
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">get_member_availability</a>(...) -> MemberAvailability</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Whether the member takes transferred calls: `available`, `away` or
`offline` (with the end time, who set it, and whether they are on a call
right now). An away/offline whose end time passed reads as `available`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.get_member_availability(
    member_id="memberId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**member_id:** `str` — Membership ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">set_member_availability</a>(...) -> MemberAvailability</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Turns transferred calls on or off for a member, in every account of the
organization: `away` or `offline`, optionally `until` a moment (then the
member is available again by itself), or `available`. The member may set
any status. An owner or admin may set another member `away` or
`offline`, and may make them `available` again only if the member did not
turn calls off themselves.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.set_member_availability(
    member_id="memberId",
    status="available",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**member_id:** `str` — Membership ID
    
</dd>
</dl>

<dl>
<dd>

**status:** `MemberAvailabilityStatus` — `available`, `away` or `offline`
    
</dd>
</dl>

<dl>
<dd>

**until:** `typing.Optional[datetime.datetime]` 

For `away`/`offline`: when it ends by itself (RFC 3339, in the future,
at most 30 days ahead). Omit for "until I change it". Not allowed with
`available`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">get_member_hours</a>(...) -> MemberHoursResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.get_member_hours(
    member_id="memberId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**member_id:** `str` — Membership ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">set_member_hours</a>(...) -> MemberHoursResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets the weekly schedule inside which transfers to people ring this
member. Outside it the member is skipped even when available for calls;
if nobody is left, the destination's nobody-available path runs. Hours
belong to the organization and apply in every account of it. The member
themselves, or an owner or admin.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif, MemberWeeklyHours
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.set_member_hours(
    member_id="memberId",
    timezone="Europe/Istanbul",
    weekly=MemberWeeklyHours(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**member_id:** `str` — Membership ID
    
</dd>
</dl>

<dl>
<dd>

**request:** `MemberHours` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">delete_member_hours</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes the schedule: the member is always within hours again. The member
themselves, or an owner or admin.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.delete_member_hours(
    member_id="memberId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**member_id:** `str` — Membership ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">get_member_tags</a>(...) -> MemberTagsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.get_member_tags(
    member_id="memberId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**member_id:** `str` — Membership ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">set_member_tags</a>(...) -> MemberTagsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets the member's complete tag list. Tags group members into teams for
transfers: an `available_humans` destination with `tags` rings only
members carrying at least one of them. Tags belong to the organization,
so the change applies in every account of the organization. Owner or
admin only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.set_member_tags(
    member_id="memberId",
    tags=[
        "sales",
        "billing"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**member_id:** `str` — Membership ID
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.List[str]` 

The member's complete tag list; it replaces the current one. Tags are
normalized: trimmed, lowercased, spaces become `-`. Allowed: `a`–`z`,
`ı ğ ü ş ö ç`, digits, `-` and `_`, at most 32 characters each, at most
20 tags. An empty list removes every tag.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">get_offer</a>(...) -> TransferOffer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A ringing offer to one of your app destinations: the same body as the
`transfer.offer` webhook. Only offers to app destinations of this account
are visible. Requires an API key with the `transfer_offers:read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.get_offer(
    offer_id="offerId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**offer_id:** `str` — Offer ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">accept_offer</a>(...) -> TransferOfferAcceptResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The first accept wins; accept before `acceptUntil`. Without a body the
reply carries a single-use WebSocket `joinUrl` for the call's audio; with
`{"sdpOffer": "<SDP>"}` the call joins over WebRTC and the reply carries
the SDP answer and ICE servers. Join within 10 seconds (20 for WebRTC) or
the offer counts as unanswered. Requires an API key with the
`transfer_offers:write` scope; repeating the accept with the same key
returns a new join.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif, AcceptTransferOfferRequest
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.accept_offer(
    offer_id="offerId",
    request=AcceptTransferOfferRequest(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**offer_id:** `str` — Offer ID
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Optional[AcceptTransferOfferRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transfers.<a href="src/talkif/transfers/client.py">decline_offer</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your app will not take this call: the transfer stops ringing it at once.
Declining an offer that already ended, or that was already accepted, does
nothing. Requires an API key with the `transfer_offers:write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from talkif import Talkif
from talkif.environment import TalkifEnvironment

client = Talkif(
    token="<token>",
    environment=TalkifEnvironment.PRODUCTION,
)

client.transfers.decline_offer(
    offer_id="offerId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**offer_id:** `str` — Offer ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

