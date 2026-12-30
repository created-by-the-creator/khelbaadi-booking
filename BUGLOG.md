### Task 2: Booking Engine Bug Fixes

### 01 — Missing 11 PM Booking Slot (C2)

**Symptom:** Customers experienced confusion because the available booking slots on the website did not match the actual operating hours of the venue.

**Root Cause:**

- **File:** `src/slots.js`
- **Function:** `openHours()`
- **Explanation:** The original function only considered regular
  operating hours and did not account for the extended closing hours
  on Fridays and Saturdays. As a result, the 11 PM booking slot
  was missing.

**Fix:** I added a condition that checks whether the venue has extended
operating hours for the selected day. This allows the additional
11 PM time slot to appear when customers book on Fridays and Saturdays.

**Test and Evidence:**
- **Test File:** `test/slots.test.js`
- **Test Name:** VN-C1 on a Saturday also has the late 23:00 slot
- **Test Result:** Passed

#### Before Fix

![Before Fix](docs/Evidences/C1%20-%20before.png)

#### After Fix

![After Fix](docs/Evidences/C1%20-%20after.png)

---

### 02 — Incorrect 5 PM Pricing (C3)

**Symptom:** Customers were charged ₹800 for a 5 PM cricket booking
instead of ₹1,400, even though 5 PM is already considered
part of peak hours.

**Root Cause:**

- **File:** `src/pricing.js`
- **Function:** `priceFor()`
- **Explanation:** The original condition used the greater-than
  operator (`> 17`), which excluded 5 PM from peak-hour pricing.
  As a result, peak pricing only started at 6 PM.

**Fix:** I changed the greater-than operator (`>`) to the
greater-than-or-equal-to operator (`>=`) because 5 PM
is the starting hour of peak pricing and should be
included in the condition.

**Test and Evidence:**

- **Test File:** `test/pricing.test.js`
- **Test Name:** weekday box cricket: off-peak before 17:00, peak from 17:00
- **Test Result:** Passed

#### Before Fix

![Before Fix](docs/Evidences/C2%20-%20before.png)

#### After Fix

![After Fix](docs/Evidences/C2%20-%20after.png)

---

### 03 — Indian Mobile Number Validation (C5)

**Symptom:**

Customers were unable to book using valid Indian mobile numbers
that included the country code (+91).

**Root Cause:**

- **File:** `src/phone.js`
- **Function:** `normalisePhone()`
- **Explanation:** The original function only removed spaces
  before validating the phone number. It did not account for
  country codes, hyphens, or leading zeros. As a result,
  valid mobile numbers with different formats were rejected.

**Fix:**

I modified the function to remove spaces and hyphens and
added conditions to identify and remove phone number prefixes.

I also included length checks to prevent the accidental removal
of digits from valid 10-digit mobile numbers. I changed `const`
to `let` to allow the variable to be reassigned during
the normalization process.

The original validation rule was retained to ensure that
the final phone number contains exactly 10 valid digits.

**Test and Evidence:**

- **Test Command:** `npm test`
- **Test Name:** one phone number may hold at most 2 slots at a time, however it is written
- **Additional Test:** invalid phone numbers are refused with 400 INVALID_PHONE
- **Test Result:** Passed

#### Before Fix

![Before Fix](docs/Evidences/C3%20-%20before.png)

#### After Fix

![After Fix](docs/Evidences/C3%20-%20after.png)

---