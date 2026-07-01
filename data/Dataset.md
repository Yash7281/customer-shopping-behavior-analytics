# Dataset Documentation

## Dataset Information

Dataset:
customer_shopping_behavior.csv

Rows:
3900

Columns:
18

---

# Data Dictionary

| Column                 | Description                |
| ---------------------- | -------------------------- |
| Customer ID            | Unique customer identifier |
| Age                    | Customer age               |
| Gender                 | Customer gender            |
| Item Purchased         | Purchased product          |
| Category               | Product category           |
| Purchase Amount (USD)  | Purchase value             |
| Location               | Customer region            |
| Size                   | Product size               |
| Color                  | Product color              |
| Season                 | Purchase season            |
| Review Rating          | Customer review            |
| Subscription Status    | Membership status          |
| Shipping Type          | Shipping selection         |
| Discount Applied       | Discount usage             |
| Promo Code Used        | Promotional code           |
| Previous Purchases     | Historical purchases       |
| Payment Method         | Payment channel            |
| Frequency of Purchases | Buying frequency           |

---

# Derived Fields

Created during processing:

* age_group
* purchase_frequency_days

---

# Data Quality

Cleaning included:

* Missing value checks
* Review rating processing
* Standardized columns
