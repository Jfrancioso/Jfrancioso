# Joey · Full-stack software engineer

[LinkedIn](https://www.linkedin.com/in/jfrancioso/) · [Chatterbub](https://chatterbub.com) · [3D video store](https://chatterbub.com/store) · [Repositories](https://github.com/Jfrancioso?tab=repositories)

I’m based in Ohio and have three years of experience building and maintaining .NET applications in production. I work primarily with **C#, ASP.NET Core, SQL Server and Vue 3**.

My background in healthcare, including service as a U.S. Army combat medic, taught me to look at a measurement in context. That habit carries into my software. When I put a number on a screen, I want people to be able to trace it back to the evidence behind it.

## Chatterbub

A movie that everyone thinks is average can earn the same score as one that half the audience loves and half hates. I built [Chatterbub](https://chatterbub.com) to show the difference.

Chatterbub analyzes public reactions to movies, TV shows, games and books. Open [Dune: Part Three](https://chatterbub.com/title/movie/1170608) to compare platforms, switch between post counts and score weights, or select a bubble to read the original post.

### Engineering decisions

- **Separate interpretation from scoring.** Claude classifies posts from X and Bluesky. Steam reviewers provide their own recommendation. C# calculates the [weighted score](https://chatterbub.com/how-it-works) and accounts for small samples.
- **Test the interpretation.** I check classifier changes against posts I’ve labeled by hand. In a separate audit of 261 quotes, I found 257 word for word in the original posts and traced the other four to quoted posts or images.
- **Control API costs.** I store score snapshots and cache results so the site can serve repeat visits without another round of paid API calls.

I also built [Chatterbubster](https://chatterbub.com/store), a second interface for the same catalog. Visitors can walk through a 3D video store, pick up a case and read audience reactions on the back.

**Production stack** · .NET 8 · Entity Framework Core · SQL Server · Vue 3 · Azure · Cloudflare · GitHub Actions

## Other work

**Medical Lab Dashboard** · A healthcare analytics project in progress. I’m building a dashboard for exploring antimicrobial susceptibility data and investigating unusual patterns in lab results.

**[PurrfectFlight](https://github.com/Jfrancioso/PurrfectFlightUnityGame)** · A 2D side-scroller I built in Unity to explore physics, sprites and collision detection in C#.

I’m particularly interested in healthcare software, data visualization and evaluating AI systems. If you’re working in any of those areas, [I’d be glad to connect](https://www.linkedin.com/in/jfrancioso/).
