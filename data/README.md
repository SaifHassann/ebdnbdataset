# ebdnb synthetic booking dataset

This project uses a deterministic, team-generated dataset of 2,000 synthetic short-term-rental bookings and 53 columns. No real guest or payment information is included.

- Classification target: `isCancelled`
- Regression target: `totalPriceCents` (integer US cents)
- Clustering unit: aggregate behavior by synthetic `guestProfileId`; exclude the identifier from the feature matrix

Do not use post-booking fields such as `status`, `cancellationActor`, or `cancellationReason` as cancellation-prediction inputs. The team reports that the TA approved using this synthetic dataset. It remains synthetic and must not be described as real-world or publicly sourced data.
