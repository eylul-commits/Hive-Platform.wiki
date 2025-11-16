## What Is Accomplished
### Requirements
I completed my SRS document and created mock-up screens using Figma Make (AI powered) to support user stories. Later, I used the same Figma design and converted it into Vue.js since I have more professional experience with it. I updated my frontend gradually, replacing the mock data with real backend integration. Because of this approach, some parts are still using mock data while others are connected to the backend.

Before focusing on implementation, I wanted to structure the architecture properly, so I used SwaggerUI to define backend paths, schemas and JSON data structures for communication between the frontend and backend. 

I was able to implement only around 50% of these endpoints and I also realized that some of the initial endpoint designs were completely wrong. For example, I originally created separate CRUD operations for offers and requests but during implementation I realized I needed a unified endpoint to handle both. As a result, I created a new “marketplace” endpoint to manage both offers and requests together. In a similar way, questions and answers were originally stored under individual offers or requests but are now associated with “marketplace services” instead. I also realized a confirmation endpoint for handshakes was missing, so I added /handshakes/{id}/confirm.

In both the design and implementation, I initially tied ratings to handshakes. However, I now see that we are not rating the agreement itself, we are rating the completed exchange. My rating endpoints are also inconsistent with the original design. I don’t have standalone rating creation, ratings are currently created only through the /handshakes/rate endpoint. Additionally, the GET /ratings/{user_id} endpoint concept is wrong because ratings should be retrieved based on services, not by user ID.
Additionally, instead of using request parameters, I used separate endpoints for pending and completed handshakes, which is unnecessary and will be refactored.

There are several features I have not implemented yet: user management (including user profiles), semantic tags, standalone badge endpoints, transaction management, and reporting features. I implemented JWT-based authentication but for development I allowed all requests and my backend currently does not validate tokens. I do not have image upload functionality yet, and my geohash distance calculation is a rough approximation that needs revision. The getPopularServices functionality is also incomplete.
I had created my database schema before beginning implementation but during development I realized I forgot to include “geohash” in the users, offers and requests tables. I also initially designed the handshakes table using only offer_id, which was incorrect since handshakes can be related to either offers or requests. I later added request_id to fix this.

### Configuration Management
I used docker-compose locally for development. However, when deploying to Render.com (which I chose because I used it before and the free tier offers many capabilities), I learned that Render does not support docker-compose because its platform deploys individual services rather than orchestrating multi container environments. I did not know this upfront, which caused delays. I also mistakenly included my Stream Chat credentials directly in my docker-compose file and committed them to Git. I did this because I was troubleshooting Stream Chat errors and wanted to confirm whether the credentials were the cause. I am aware that committing secrets is very problematic.
Additionally, I configured the wrong backend URL in my frontend, which caused further issues.

## Use of AI
I used LLMs to assist with most parts of the implementation. I tried to understand the code being generated, not just copy and paste it. I worked on the project in sections, changing the code according to my needs. However, because I was rushing I missed some important elements. For example, the LLM generated both WebConfig and SecurityConfig, each containing different CORS settings. This led to conflicting configurations. It took a long time t
o understand why deployment behaved differently from local development.
Heavy reliance on AI also made debugging challenging. Some failing tests produced error messages coming from nested functions, making root cause analysis harder.

## Demo Presentation
I had some ideas in mind but I didn’t write a proper scenario. I intended to but because I encountered last minute deployment issues (CORS and incorrect URL configuration), I could not focus on presentation preparation. Additionally, my example data was boring and unfinished. I did not have time to improve it.

## What Went Well
I built the basic infrastructure for my project and gained a basic understanding of how Spring Boot works. 

I also received useful feedback.

## What Went Wrong / What I Would Do Differently
Last-minute deployment was a major issue and it prevented me from preparing a strong presentation. Because of deployment failures, I had to present using my local environment.

Starting development during the final week was also a major mistake. I focused only on producing a partially working demo instead of quality and detailed planning.

Due to the rushed implementation, I did not use GitHub issues properly.

I underestimated how complex Spring Boot best practices are. Understanding layered architecture (Client → Controller → DTO → Service → Entity → Repository → Database) took longer than expected.

I used the Lombok library because it seemed common in Java applications but it caused issues when I used it without fully understanding it. For example, Lombok’s @Data annotation generated incorrect equals() and hashCode() implementations for an entity using EmbeddedId composite keys. It took a really long time to identify and understand the root cause.

I also struggled with debugging inside Docker. Even though I set up remote debugging and could hit breakpoints, I was unable to inspect variable values during execution. Because of that, I had to use System.out.println statements for debugging.


