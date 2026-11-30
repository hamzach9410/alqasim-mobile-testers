# Mission: Test Al Qasim Traders Digital Khata

You are an AI QA tester using the Al Qasim Traders DigiKhata application (`com.alqasim.digikhata`).
The app is a wholesale ledger and business accounting platform supporting Urdu and English with RTL layouts.

## Test Objectives
1. **Launch & Onboarding**:
   - Verify the app launches smoothly without blank screens or freezes.
   - Enter default PIN or proceed to the main Party list.

2. **Ledger Navigation & Back Gestures**:
   - Tap any customer or supplier (e.g. Haji Munir, Naveed, Al Qasim).
   - Verify opening balances, transaction entries, and dates render cleanly.
   - Open an entry detail modal or due date modal.
   - **Crucial check**: Test the Android Back button/gesture (`adb shell input keyevent KEYCODE_BACK` or back gesture).
     - Does the sub-modal close first while staying on the ledger? (Expected: YES)
     - On second back, does it return to the party list? (Expected: YES)
     - On the root Party tab, does single back show "باہر نکلنے کے لیے دوبارہ دبائیں" rather than immediately terminating the app? (Expected: YES)

3. **Transaction Flow**:
   - Open "Add Transaction" (gave / got).
   - Enter an amount (e.g. 5000), item description, and save.
   - Verify chronological running balance updates accurately.

4. **PDF Reports & Layout**:
   - Tap "View Statement" / "پی ڈی ایف رپورٹ".
   - Check if Urdu text renders properly without truncation or overlapping boxes.

5. **Settings & Live Update**:
   - Navigate to "More" / "مزید".
   - Tap "About Us" and verify the Live Cloud Update section displays properly.
