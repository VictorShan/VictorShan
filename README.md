# Victor Shan

I'm a software engineer in Seattle with over four years at Amazon Web Services (AWS), building availability systems end to end. I work on detecting Availability Zone events, recovering from them automatically, and testing that the recovery works.

## How I work

- I lead designs, run them through review and write the customer documentation.
- I check distributed system redesigns with TLA+ models.
- I write deterministic tests that run the real service against in-memory fakes of AWS.
- I build safeguards into risky operations such as traffic shifts: canaries, impact checks, timeouts and automatic rollback.
- I take part in on-call and incident response, review code across teams and mentor.

## Experience

### Software Engineer II, AWS

July 2024 to present

- Designed and shipped automatic return of AWS Lambda traffic to a recovered Availability Zone.
- Led the redesign of a distributed rule scheduler.

### Software Engineer, AWS

August 2022 to July 2024

- Built the production version of the zone event detection behind Application Recovery Controller zonal autoshift, announced at AWS re:Invent 2023.
- Added zonal shift as an automatic way for AWS Lambda to move traffic away from an impaired Availability Zone.
- Shipped customer-published health metrics, from the Java client and CDK library to the service.

### Earlier

- Software Development Engineer Intern at AWS, June to September 2021. I built an API service that replaced a command-line workflow.
- Undergraduate research assistant at the University of Washington's Molecular Information Systems Lab, 2020 to 2022. I modeled errors and error recovery in DNA data storage.
- Teaching assistant for web programming at the University of Washington, March to June 2021.

## Projects

- [Lunch Wheel](https://github.com/VictorShan/wheel) picks where to eat, or anything else on a list. A spin on one device spins the wheel on every device viewing it. It uses Next.js, TypeScript, Drizzle, Turso and Pusher.
- [Tic-tac-toe](https://github.com/VictorShan/tic-tac-toe) is a realtime multiplayer game on Firebase, with a computer opponent that uses minimax with alpha-beta pruning.
- [Song transcription](https://github.com/VictorShan/song-transcription) fine-tunes wav2vec 2.0 to line up sung lyrics with audio. I built it for a machine learning course at the University of Texas at Austin.
- I built the University of Washington iGEM team's [club website](https://github.com/uwigem/uwigem2020-react) and [2021 competition wiki](https://github.com/uwigem/wiki2021) with others, in React.

## Skills

- Languages: Java, TypeScript, Python, SQL and TLA+
- AWS: Lambda, DynamoDB, CloudWatch, CDK and Application Recovery Controller
- Tools: Git, Linux and React
- AI: agents and developer tools based on large language models

## Education

B.S. in Computer Science with a minor in Mathematics, University of Washington, 2022

## GitHub stats

[![Victor's GitHub contributions over the last year](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=VictorShan)](https://github.com/VictorShan)

## Links

- [Website](https://victorshan.github.io/)
- [LinkedIn](https://www.linkedin.com/in/victorshanvs/)
