# Internet Data Quotas

The **Internet Data Quotas** feature lets you set per-device bandwidth caps over recurring periods. When a device exceeds its allocated data, IPLoom automatically blocks its internet access via [OpenWrt](../integrations/openwrt.md) until the next reset cycle or an administrator override.

## Key Features
- **Flexible Limits**: Set consumption caps in Megabytes (MB).
- **Recurring Periods**: Reset automatically on a 24-hour, weekly, or monthly cadence.
- **Real-Time Tracking**: Usage increments as IPLoom polls `nlbwmon` bandwidth deltas from OpenWrt.
- **Automated Enforcement**: Evaluated every 60 seconds by the background policy worker.

## Configuration

1. Open the target device's **Device Details** page.
2. Select the **Access Control** tab.
3. Scroll to the **Internet Data Quota** section.
4. Enter the **Limit (MB)** and **Reset Period**.
5. Toggle **Enabled** and click **Save Quota Policy**.

![Device Details — Internet Data Quota Manager](../img/device-details-quota.png)

## How It Works

### 1. Data Collection
During each OpenWrt sync, IPLoom calculates the byte delta since the previous poll and increments `current_usage` for that device.

### 2. Policy Evaluation & Auto-Reset
Every 60 seconds, `check_and_apply_quotas`:
- Compares `current_usage` against `limit_bytes` and flags `is_quota_exceeded` when reached.
- Resets `current_usage` to `0` and updates `last_reset_at` once `period_hours` have elapsed.
- Clears any active `is_manual_unblock` override on period reset so policies re-engage cleanly for the new cycle.

### 3. Policy Precedence
Data quotas share IPLoom's unified policy resolver with manual blocks and recurring schedules. See [Access Scheduling — Policy Resolver (Priority Matrix)](access-scheduling.md#4-policy-resolver-priority-matrix) for the exact precedence rules.

## Manual Reset vs. Override

- **Usage Reset**: Click the **Reset** icon to zero out `current_usage` and clear `is_quota_exceeded` without bypassing active schedules.
- **Administrator Unblock Override**: Click **Manually Restore Access** to apply a highest-priority unblock that bypasses both quotas and schedules (protected by a confirmation modal).

## Developer References

- **Database Table (`device_quotas`)**: See [Database Schema](../developer/database-schema.md#device_quotas).
- **REST Endpoints (`/api/v1/internet-quotas/...`)**: See [API Reference](../developer/api-reference.md#internet-quotas).
