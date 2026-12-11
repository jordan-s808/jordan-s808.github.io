---
layout: essay
type: essay
title: "Patterns in Design"
# All dates must be YYYY-MM-DD format!
date: 2026-12-10
published: True
labels:
  - Design patterns
---



## Patterns and Components

I believe design patterns are easier to understand than they sound. A design pattern is a common way to solve a problem that shows up again and again in code. It isn't code you copy. It's an idea you reuse.

## Why They Help

Patterns save time because someone already figured out the solution. They also give programmers shared names for ideas. Telling someone to use the Observer pattern is faster than explaining the whole idea. However, using a pattern when you don't need one just makes code harder to read.

## Patterns in My Final Project

My final project used React, Next.js, and React-Bootstrap. I didn't think about patterns while building it, but I was using them in my cards and buttons.

## Composite: Cards Made of Smaller Parts

The Composite pattern means building big things out of smaller pieces and treating them all the same way. In my project, each event is shown as a Bootstrap card:

```ruby
<Card.Body>
  <Card.Title className={styles.title}>{event.title}</Card.Title>
  <Card.Subtitle className={`mb-2 ${styles.subtitle}`}>
    ...
  </Card.Subtitle>
</Card.Body>
```
The card is made of a body, a title, and a subtitle. The page is then made of many event cards. Each piece is just a component, whether it's one title or the whole page.

## Observer: Cards That Light Up When Selected

The Observer pattern means that when something changes, everything watching it updates on its own. In my project, some cards can be clicked to select them:

```ruby
<Card
  role="button"
  onClick={() => toggle(name)}
  className={`h-100 text-center p-4 shadow-sm ${
    active ? 'border-info border-3' : ''
  }`}
  style={{
    backgroundColor: active
      ? 'rgba(255, 255, 255, 0.65)'
      : 'rgba(255, 255, 255, 0.3)',
    borderRadius: '24px',
    backdropFilter: 'blur(8px)',
  }}
>
  <div style={{ fontSize: '4rem' }}>{icon}</div>
  <h4 className="mt-3">{name}</h4>
  <p className="mb-0 small">{description}</p>
</Card>
```

Clicking a card calls toggle, which changes what is selected. I never tell the card to change its color. React notices the change and re-renders the card, and because active is now true, it gets a blue border and a brighter background. If it gets clicked again, it goes back to normal by itself. The card just watches its data and updates when that data changes.

<div class="rounded float-start pe-4 pb-2" style="width:350px;"> 
  <img class="rounded img-fluid" src="../img/image_2026-12-10_230314916.png" width="350" alt="An example of card">
</div>

<br>

## Takeaway

Design patterns are reusable ideas for solving common coding problems. In my final project, I used the Composite pattern to build each event card from smaller parts and then build my page from those cards, the Strategy pattern to give my New post button its job by passing in a function, and the Observer pattern to make my selectable cards update themselves when they are clicked. Learning their names didn't change my code, but it helped me understand why my code works.

**AI Disclaimer: AI used for spelling and grammar checks. Thoughts, Ideas, Writing, are all the work of the Author**
