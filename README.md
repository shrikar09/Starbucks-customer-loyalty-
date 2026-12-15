# Starbucks customer loyalty analysis

This repository contains an MSc analysis notebook on customer loyalty and a companion web app for exploring repeat-purchase offers.

## Loyalty Offer Simulator

[Open the live demo](https://loyalty-offer-simulator.vercel.app/)

[Open the app source](docs/index.html). Set the audience size, repeat-purchase rates with and without an offer, contribution per sale and campaign costs. The calculator estimates additional repeat purchases, net incremental contribution and the purchase rate needed to break even.

The app uses illustrative inputs and deterministic calculations. The notebook’s model is separate from the calculator. Use a randomised holdout to estimate campaign uplift before using the simulator to make decisions.

Open `docs/index.html` in a browser to run the app locally. The Vercel configuration serves the static files in `docs/`.

## Analysis and simulator workflow

```mermaid
flowchart TD
  A["Customer loyalty data"] --> B["MSc analysis notebook"]
  C["Audience, purchase rates and costs"] --> D["Loyalty Offer Simulator"]
  D --> E["Break-even rate and incremental contribution"]
```

The simulator uses viewer-entered scenarios. The notebook documents the separate loyalty analysis.

## Analysis notebook

[View the MSc analysis notebook](Copy_of_Shrikar_MSc_Thesis_Analysis_and_machine_learning_.ipynb).
