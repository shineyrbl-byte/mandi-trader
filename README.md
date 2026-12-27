# Mandi Trader

One old truck, five markets and thirty days. Buy cheap, sell dear, avoid the goats.

**Play it: https://shineyrbl-byte.github.io/mandi-trader/**

![Mandi Trader](screenshot.png)

## How to play

Buy things where they are cheap, drive them to a town where they are dear, and sell. The road costs days and diesel. Onions and mangoes go bad. Read the news at the tea stall, because it comes a day or two early. The money is pretend.

## How it works

Every town has its own usual price for each thing, and the prices wander a little every day. Selling a lot pushes the price down. The tests check that nobody can earn money by buying and selling in the same town, and that a careful trader beats a careless one.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
