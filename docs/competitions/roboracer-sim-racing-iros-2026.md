# RoboRacer Sim Racing League @ IROS 2026

![RoboRacer Sim Racing League @ IROS 2026](../assets/images/banners/RoboRacer Sim Racing @ IROS 2026.png)

## About

<p align="justify">
<b>RoboRacer Autonomous Racing</b> is a semi-regular competition organized by an international community of researchers, engineers, and autonomous systems enthusiasts. The teams participating in the <b>31st RoboRacer Autonomous Racing Competition</b> at <a href="https://2026.ieee-iros.org">IROS 2026</a> will write software for a 1:10 scaled autonomous racecar to fulfill the objectives of the competition: <b><i>drive fast but don’t crash!</i></b>
</p>

<p align="justify">
This time, we are organizing the sixth <b>RoboRacer Sim Racing League</b>, which leverages <a href="https://autodrive-ecosystem.github.io">AutoDRIVE Ecosystem</a> to model and simulate the digital twin of a RoboRacer racecar within a virtual racetrack. Please see the accompanying video for a glimpse of the RoboRacer digital twins in action.
</p>

<div style="display: flex; justify-content: center;">
<iframe style="aspect-ratio: 16/9; width: 100% !important;" src="https://www.youtube.com/embed/Rq7Wwcwn1uk?si=ngvop2-SfJJOIjWJ" title="Digital Twin of RoboRacer in AutoDRIVE Simulator" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

<p align="justify">
The main focus of the Sim Racing League is a virtual competition with simulated cars and environments, which is accessible to everyone across the globe. For the <a href="https://2026.ieee-iros.org">IROS 2026</a> competition, each team will be provided with a standardized simulation setup (in the form of a digital twin of the RoboRacer vehicle, and a digital twin of the Porto racetrack) within the high-fidelity <a href="https://github.com/Tinker-Twins/AutoDRIVE/tree/AutoDRIVE-Simulator">AutoDRIVE Simulator</a>. Additionally, teams will also be provided with a working implementation of the <a href="https://github.com/Tinker-Twins/AutoDRIVE/tree/AutoDRIVE-Devkit">AutoDRIVE Devkit</a> to get started with developing their autonomy algorithms. Teams will have to develop perception, planning, and control algorithms to parse the real-time sensor data streamed from the simulator and generate control commands to be fed back to the simulated vehicle.
</p>

<p align="justify">
The competition will take place in 2 stages:
</p>

<ul class="justify-list">
  <li><b>Qualification Race:</b> Teams will demonstrate their ability to complete multiple laps around the practice track without colliding with the track bounds at run time.</li>
  <li><b>Time-Attack Race:</b> Teams will compete against the clock, on a previously unseen racetrack, to secure a position on the leaderboard.</li>
</ul>

<p align="justify">
Since the vehicle, the sensors, the simulator, and the devkit are standardized, teams must develop robust racing algorithms that can deal with the uncertainties of an unseen racetrack.
</p>

!!! Tip
    If you are interested in autonomously racing physical RoboRacer vehicles, please check out the website for [31st RoboRacer Autonomous Racing Competition](https://iros2026-race.roboracer.ai), which will be held in person at <a href="https://2026.ieee-iros.org">IROS 2026</a>. You can always register and compete in both physical and virtual competitions!

## Organizers

| <img src="/../assets/images/people/Rahul Mangharam.png" width="125"> | <img src="/../assets/images/people/Venkat Krovi.png" width="125"> | <img src="/../assets/images/people/Johannes Betz.png" width="125"> | <img src="/../assets/images/people/John Dolan.png" width="125"> |
|:------------------:|:-------------------:|:-------------------:|:-------------------:|
| [**Dr. Rahul Mangharam**](mailto:rahulm@seas.upenn.edu) | [**Dr. Venkat Krovi**](mailto:vkrovi@clemson.edu) | [**Dr. Johannes Betz**](mailto:johannes.betz@tum.de) | [**Dr. John Dolan**](mailto:jdolan@andrew.cmu.edu) |
| <img src="/../assets/images/people/Wenshan Wang.png" width="125"> | <img src="/../assets/images/people/Chinmay Samak.png" width="125"> | <img src="/../assets/images/people/Tanmay Samak.png" width="125"> | <img src="/../assets/images/people/Ahmad Amine.png" width="125"> |
 [**Dr. Wenshan Wang**](mailto:wenshanw@andrew.cmu.edu) | [**Chinmay Samak**](mailto:csamak@clemson.edu) | [**Tanmay Samak**](mailto:tsamak@clemson.edu) | [**Ahmad Amine**](mailto:aminea@seas.upenn.edu) |

## Timeline

!!! warning
    Timeline is subject to change. Please keep checking this page for any updates.

| DATE                              | EVENT                          |
|:----------------------------------|:-------------------------------|
| Aug 05, 2026                      | Registration Opens             |
| Sep 06, 2026                      | Registration Closes            |
| Sep 12, 2026                      | Qualification Round Submission |
| Sep 13, 2026                      | Qualification Round Evaluation |
| Sep 14, 2026                      | Qualification Results Declared |
| Sep 16, 2026                      | Competition Track Released     |
| Sep 19, 2026                      | Final Race Submission          |
| Sep 20, 2026                      | Final Race Evaluation          |
| Sep 21, 2026                      | Competition Results Declared   |

<p align="justify">
Following is a brief summary of each event:
</p>

<ul class="justify-list">
  <li><b>Registration:</b> Interested teams will register for the Sim Racing League.</li>
  <li><b>Qualification Round:</b> Teams will demonstrate successful completion of 10 laps around the practice track provided ahead of time.</li>
  <li><b>Qualification Results:</b> Standings of all the qualified teams will be released.</li>
  <li><b>Competition Track:</b> Organizers will release the actual "competition track", which will be used for the final race. This track may be replicated in the physical race as well.</li>
  <li><b>Final Race:</b> Organizers will collect containerized algorithms from each team and connect them with the containerized simulator. Performance metrics of each team will be recorded.</li>
  <li><b>Competition Results:</b> Standings of all the teams for the final race will be released.</li>
</ul>

!!! info
    The RoboRacer Sim Racing League will be held approximately 1 week ahead of <a href="https://2026.ieee-iros.org">IROS 2026</a> and the performance metrics will be made available to the teams. Discussions are underway with the IROS organizing team to allow teams to analyze and present their approach/results in a short (~10 min) presentation in a special session at <a href="https://2026.ieee-iros.org">IROS 2026</a>.

## Resources

<img src="/../assets/images/logos/AutoDRIVE Logo.png" width="24.5%" align="left"/>
<p align="justify">
<a href="https://autodrive-ecosystem.github.io/">AutoDRIVE</a> is envisioned to be an open, comprehensive, flexible and integrated cyber-physical ecosystem for enhancing autonomous driving research and education. It bridges the gap between software simulation and hardware deployment by providing the <a href="https://github.com/Tinker-Twins/AutoDRIVE/tree/AutoDRIVE-Simulator">AutoDRIVE Simulator</a> and <a href="https://github.com/Tinker-Twins/AutoDRIVE/tree/AutoDRIVE-Testbed">AutoDRIVE Testbed</a>, a well-suited duo for real2sim and sim2real transfer targeting vehicles and environments of varying scales and operational design domains. It also offers <a href="https://github.com/Tinker-Twins/AutoDRIVE/tree/AutoDRIVE-Devkit">AutoDRIVE Devkit</a>, a developer's kit for rapid and flexible development of autonomy algorithms using a variety of programming languages and software frameworks. For the Sim Racing League, teams will develop their autonomous racing algorithms using the AutoDRIVE Devkit to interface with the AutoDRIVE Simulator in real-time.
</p>

<img src="/../assets/images/logos/RoboRacer Logo.png" width="24.5%" align="right"/>
<p align="justify">
<a href="https://roboracer.ai">RoboRacer</a> is an <a href="https://roboracer.ai/about">international community</a> of researchers, engineers, and autonomous systems enthusiasts. It is centered around the idea of converting a 1:10 scale RC car into an autonomous vehicle for research and education; check out the <a href="https://roboracer.ai/build">documentation</a> to build your own RoboRacer autonomous racecar. Additionally, if you are new to the field of autonomous racing, you can refer to the complete <a href="https://roboracer.ai/learn">course material</a>, which is open sourced. If you already have some experience with autonomous racing, feel free to delve deeper into the <a href="https://roboracer.ai/research">research</a> enabled by RoboRacer. Lastly, you can also check out the physical <a href="https://roboracer.ai/race">RoboRacer races</a> that are being organized all around the world. For the Sim Racing League, teams will not require a physical RoboRacer vehicle; however, the learning resources can certainly be useful to get your autonomous racing fundamentals right!
</p>

<p align="justify">
We recommend all the teams interested in participating in the RoboRacer Sim Racing League to get accustomed with the competition. Following are a few resources to get you started:
</p>

<div class="grid cards" markdown>

-   :material-file-document:{ .lg .middle } __Competition Documents__

    ---

    Learn about the competition rules and technical aspects of the framework.

    [:material-open-in-new: **Competition Rules**](../roboracer-sim-racing-rules-2026)

    [:material-open-in-new: **Technical Guide**](../roboracer-sim-racing-guide-2026)

-   :material-docker:{ .lg .middle } __Docker Containers__

    ---

    Download base container images for the competition and start developing your algorithms.

    [:material-open-in-new: **AutoDRIVE Simulator:**](https://hub.docker.com/r/autodriveecosystem/autodrive_roboracer_sim) [`explore`](https://hub.docker.com/layers/autodriveecosystem/autodrive_roboracer_sim/2026-iros-explore/images/sha256-1a26bcc8b91fe845f2caafb95533bf3606092502430efca493709e167a5adb40) | [`practice`](https://hub.docker.com/layers/autodriveecosystem/autodrive_roboracer_sim/2026-iros-practice/images/sha256-b4bbda41fdb1da7a2eadba4350ed3a0cb5020e7eb783454e78399ef5852dbd76) | [`compete`](https://hub.docker.com/repository/docker/autodriveecosystem/autodrive_roboracer_sim/tags/2026-iros-compete/sha256:749fbef07942109d18497cbcf6ffe9452e06ae487f2bfc915e92440bc4b4663d)

    [:material-open-in-new: **AutoDRIVE Devkit:**](https://hub.docker.com/r/autodriveecosystem/autodrive_roboracer_api) [`explore`](https://hub.docker.com/layers/autodriveecosystem/autodrive_roboracer_api/2026-iros-explore/images/sha256-8ed816a4e0db62d69c3791a698c82d52710141993a6a1097ca4cda4ec27d409c) | [`practice`](https://hub.docker.com/layers/autodriveecosystem/autodrive_roboracer_api/2026-iros-practice/images/sha256-6e4c29536b7283a1a7322473d46dab2d4ad5513cf40d1bdfc908ee9d408e26e9) | [`compete`](https://hub.docker.com/repository/docker/autodriveecosystem/autodrive_roboracer_api/tags/2026-iros-compete/sha256:4ce4334657feb4c6760aa61f23a76f8962bf80e8e746e2547b082985a95a46a2)

-   :material-monitor:{ .lg .middle } __Local Resources__

    ---

    Get started with the competition framework locally, and worry about containerization later. 

    **AutoDRIVE Simulator:**
    
    `explore`&nbsp;&nbsp;&nbsp; [:simple-linux: Linux](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/releases/download/2026-iros/autodrive_simulator_explore_linux.zip) | [:material-microsoft: Windows](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/releases/download/2026-iros/autodrive_simulator_explore_windows.zip) | [:simple-apple: macOS](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/releases/download/2026-iros/autodrive_simulator_explore_macos.zip)

    `practice`&nbsp; [:simple-linux: Linux](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/releases/download/2026-iros/autodrive_simulator_practice_linux.zip) | [:material-microsoft: Windows](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/releases/download/2026-iros/autodrive_simulator_practice_windows.zip) | [:simple-apple: macOS](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/releases/download/2026-iros/autodrive_simulator_practice_macos.zip)

    `compete`&nbsp;&nbsp;&nbsp; [:simple-linux: Linux](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/releases/download/2026-iros/autodrive_simulator_compete_linux.zip) | [:material-microsoft: Windows](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/releases/download/2026-iros/autodrive_simulator_compete_windows.zip) | [:simple-apple: macOS](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/releases/download/2026-iros/autodrive_simulator_compete_macos.zip)

    **AutoDRIVE Devkit:**
    
    [:simple-ros: ROS 2](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/releases/download/2026-iros/autodrive_devkit.zip)

-   :octicons-link-16:{ .lg .middle } __Quick Links__

    ---

    Links to be kept at your fingertips, for a smooth ride throughout the competition.

    **Schedule:** [:material-calendar-clock: Timeline](#timeline)

    **Registration:** [:material-file-document-edit: Form](https://forms.gle/MiuoSMYQ4z6QACLS6)
    
    **Documentation:** [:material-file-document: Rule Book](../roboracer-sim-racing-rules-2026) | [:material-file-document: Tech Guide](../roboracer-sim-racing-guide-2026)

    **Communication:** [:material-slack: Slack](https://join.slack.com/t/autodrive-ecosystem/shared_invite/zt-48txi68ja-4UGptYTuzFXjDHFAQFfzWA)

    **Submission:** [:material-file-document-edit: Phase 1](https://forms.gle/vD23wGS8JkmAZXt79) | [:material-file-document-edit: Phase 2](https://forms.gle/2FgnJR71FVQgqYXs5)

    **Results:** [:fontawesome-solid-trophy: Phase 1](#results) | [:fontawesome-solid-trophy: Phase 2](#results)
</div>

!!! question
    You can post general questions on the [:material-slack: AutoDRIVE Slack](https://join.slack.com/t/autodrive-ecosystem/shared_invite/zt-48txi68ja-4UGptYTuzFXjDHFAQFfzWA) workspace; this is the preferred modality. Technical questions can be also posted as [:material-github: GitHub Issues](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/issues) or [:material-github: GitHub Discussions](https://github.com/AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Sim-Racing/discussions). For any other questions or concerns that cannot be posted publicly, please contact [:material-email: Chinmay Samak](mailto:csamak@clemson.edu) or [:material-email: Tanmay Samak](mailto:tsamak@clemson.edu).

## Registration

<p align="justify">
This competition is open to everyone around the world - students, researchers, hobbyists, professionals, or anyone else who is interested. A team can consist of multiple teammates. Teams with only one person are also allowed. However, a person cannot be a part of more than one team.
</p>

<div style="display: flex; justify-content: center;">
<a class="md-button" href="https://forms.gle/MiuoSMYQ4z6QACLS6"><span class="twemoji"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M6 2c-1.11 0-2 .89-2 2v16a2 2 0 0 0 2 2h4v-1.91L12.09 18H6v-2h8.09l2-2H6v-2h12.09L20 10.09V8l-6-6H6m7 1.5L18.5 9H13V3.5m7.15 9.5a.55.55 0 0 0-.4.16l-1.02 1.02 2.09 2.08 1.02-1.01c.21-.22.21-.58 0-.79l-1.3-1.3a.544.544 0 0 0-.39-.16m-2.01 1.77L12 20.92V23h2.08l6.15-6.15-2.09-2.08Z"/></svg></span> Registration Form</a>
</div>

<p align="justify">
Registration for the Sim Racing League is free of cost and separate from the Physical Racing League and the conference/event registrations themselves. The above form signs you up only for the Sim Racing League. Although you can participate in the Sim Racing League without attending the conference/event, we strongly encourage all competition participants to attend the conference/event in person. This will help you connect with the broader AutoDRIVE and RoboRacer communities, and you can also witness/participate in the physical RoboRacer autonomous racing competition!
</p>

<p align="justify">
Registered teams are added to the following table:
</p>

| SR. NO. | TEAM NAME                 | TEAM MEMBERS                  | ORGANIZATION                              | COUNTRY                              |
|:--------|:--------------------------|:------------------------------|:------------------------------------------|:-------------------------------------|
| 01      | bracavisionai             | Luis Bracamontes              | Personal                                  | Mexico                               |
| 02      | GhostLine Racing          | Shreyash Kinhikar             | Personal                                  | India                                |
| 03      | VectorDrive               | Abdulrahman Saadeldin         | Personal                                  | Egypt                                |
| 04      | JARVIS                    | Rohit Balaji N                | SRM Institute of Science and Technology   | India                                |
| 05      | Siga Siga Racing Team     | Kirill Smirnov<br/>Nikita Fokin<br/>Nikolay Mikolaychuk | K. Smirnov Robotics LTD | Cyprus                       |
| 06      | Lunia                     | Zehao Wang                    | KU Leuven                                 | Belgium                              |
| 07      | We ain't slippin          | Niklas Holle                  | Personal                                  | Germany                              |
| 08      | Cedric Hollande           | Cedric Hollande               | xLAB, University of Pennsylvania          | United States of America (USA)       |
| 09      | NTU DeepSpeed             | Ting-Ju Chen<br/>Baba Purandara Moolya<br/>Chennupati Sri Siva Sai Abhiram<br/>Eduardo Fernandes de Conto<br/>Kah Lok Wong<br/>Mu-En Li<br/>Raditya Chema Hafizh Pradigta<br/>S Sarvajana Hari<br/>Yun-Tung Lee | Nanyang Technological University | Singapore |
| 10      | Traxon Racing             | Jackson Yanek                 | Personal                                  | United States of America (USA)       |
| 11      | ARC                       | Ram Charan Akula              | Personal                                  | India                                |
| 12      | Penn RoboRacer            | Keshav Mohta                  | University of Pennsylvania                | United States of America (USA)       |
| 13      | F1A                       | Shadow Ri<br/>Sonic Ri        | F1A                                       | Egypt                                |
| 14      | XOYO                      | Shashank<br/>Chaarvi<br/>Santhosh<br/>Dhanalaxmi | M. S. Ramaiah University of Applied Sciences | India          |
| 15      | Huginn & Muninn           | Aditya Choudhary              | Personal                                  | United States of America (USA)       |
| 16      | E-Rally                   | Ahmed Mohammed<br/>Ahmed El Ashiry<br/>Morad Singer | Helwan University   | Egypt                                |
| 17      | Hakuna_Matata             | Shalem Bakth Singh Badampudi<br/>Venkata Manvitha Tatikonda<br/>Anudeep Dondapati<br/>Venkata Karthik Thallam | Personal | India |
| 18      | armoured_alpha            | Akash Kanagala                | nxtwave                                   | India                                |
| 19      | Innomer                   | Mann Bhanushali               | Personal                                  | India                                |
| 20      | Barq Racing               | Abdullah Naeem<br/>Muhammad Usman<br/>Adil Mubashir Chaudhry | Personal   | Pakistan                             |
| 21      | Prakhar                   | Prakhar Dwivedi               | Personal                                  | India                                |
| 22      | Element                   | Sree Aslesh Penisetty         | Personal                                  | United States of America (USA)       |
| 23      | Shiam                     | Shiam Chuttoo                 | Personal                                  | United Kingdom (UK)                  |
| 24      | singleroom                | Manish Rasamalla              | Indian Institute of Technology, Kharagpur | India                                |
| 25      | CEM Navigators            | Shyam Rithin Suresh Kumar<br/>Chitra Kaverappa<br/>Manikandan Ganesan | SRM Institute of Science and Technology | India |
| 26      | Torque Dirty To Me        | Krishna Chochipatla           | Indian Institute of Technology, Kharagpur | India                                |
| 27      | Phantom Arrow             | Rohit Hemachandra Pillai      | Personal                                  | Germany                              |
| 28      | APEX                      | Dongbeen Jeon<br/>Youngrok Kim<br/>Joonhyung Im<br/>Minji Jung<br/>Jaehyung Choi | Inje University | South Korea  |
| 29      | Solo Dev                  | Yiu Wa Hung                   | Personal                                  | Germany                              |
| 30      | MonacoF1                  | Emiliano Alban<br/>Michel Hidalgo<br/>Gerardo Puga<br/>Rodrigo Alcobero<br/>Ignacio Bugueno | Ekumen | Argentina, Chile, Ecuador |
| 31      | Tk                        | Fangfei Fan                   | The University of New South Wales         | Australia                            |
| 32      | YallaAE                   | Bushra AlShehhi               | MBZUAI                                    | United Arab Emirates (UAE)           |
| 33      | Botzilla                  | Nilum Mudaliarachchi<br/>Tharusha Udana | University of Moratuwa          | Sri Lanka                            |
| 34      | DaVinci                   | Ishan Bala                    | Personal                                  | India                                |
| 35      | Bhuna Khichuri Racers     | Al Mahir Ahmed                | BRAC University                           | Bangladesh                           |
| 36      | SpaceRacer                | Haorong Yuan<br/>Shengyao Lan | Shenzhen University                       | China                                |
| 37      | IDEA_LAB                  | Junseo Jang<br/>Jong-ah Ha<br/>Jaehyeong Kim | Gyeongsang National University | South Korea                      |
| 38      | Go-Go-Taro                | Soya Aoki                     | Personal                                  | Japan                                |
| 39      | Team Proboticists         | Srinjoy Ganguly<br/>Ankit Meda<br/>Deepak G<br/>Vidit Gupta<br/>Priyanshu Bansal<br/>Vansh Lohia | Indian Institute of Technology, Kharagpur | India |
| 40      | FirstName LastName        | Sandip Das                    | Personal                                  | India                                |
| 41      | Penguin                   | Private                       | Personal                                  | Madagascar                           |
| 42      | Mamba                     | Hariharan Ravichandran        | Personal                                  | India                                |
| 43      | rulim                     | Mikhail Shulga                | MIPT                                      | Russia                               |
| 44      | Assiut Motorsport         | Ahmed Ashraf Hashem<br/>Steven Joseph Ibrahim<br/>Sama Ahmed<br/>Mohammed Yasser Mohammed<br/>Sajda Mohammed Shaker<br/>Aisha Ahmed Mohamed<br/>Seif Eldaby<br/>Jana Mahmoud Fahmy<br/>Mohamed Fouad Elgohary<br/>Mohamed Emadeldeen<br/>Doaa Essam<br/>Abdulrahman Yasser Fouad | Assiut University | Egypt |
| 45      | ASUF1Tenth                | Mohamed Hany<br/>Moaz Ahmed<br/>Mohamed Mahmoud<br/>Belal Anas | Faculty of Engineering, Ain Shams University | Egypt |
| 46      | Light Year                | Aahan Kumbham                 | Panther Creek High School                 | United States of America (USA)       |
| 47      | Sagol                     | JoonCheol Park<br/>Jiyul Park | Personal                                  | South Korea                          |
| 48      | UNISAFE                   | Jaechan Shin<br/>Sunhwi Kim   | Ulsan National Institute of Science and Technology (UNIST) | South Korea         |
| 49      | \*whoosh\*                | Adham Fayad                   | Personal                                  | Egypt                                |
| 50      | Autonomous Ground Vehicle | Jinansh Dalal<br/>Abhishek Lakote<br/>Aryan Pokhriyal<br/>Mahin Sankleja<br/>Netra Nandankar<br/>Oishi Nandi<br/>Ratharv Rathore<br/>Rohan Singh<br/>Shrey Nayakpara<br/>Siddharth Sreejith<br/>Tanishq Saxena<br/>Uday Kalyan S<br/>Uddipto Mandal<br/>Yash Shah<br/>Yug Bargaway<br/> | Indian Institute of Technology, Kharagpur | India |
| 51      | Rostamza_JKU_ITS          | Aida Rostamza                 | Johannes Kepler University Linz           | Austria                              |
| 52      | Apex Autonomy             | Prajwal Thakur<br/>Alvin Cheriyan | Personal                              | India                                |
| 53      | Team Abhiyaan             | Alan Royce Gabriel Samuel<br/>Ashwaat Tarun Thirukumarsubbiah Shriraam<br/>Madhav Pradeep<br/>Yash Purswani<br/>Vishal Senthilkumar<br/>Nikhilram<br/>Siddharth R<br/>Deva Kaushik | Indian Institute of Technology, Madras | India |
| 54      | Δ 2RQ                     | Krishn Singh                  | Indian Institute of Technology, Madras    | India                                |
| 55      | FEBAuto                   | Pranav Bhatt                  | University of California, Berkeley        | United States of America (USA)       |

!!! note
    The above table will be updated with newly registered teams within a few days of registration. Please contact [:material-email: Chinmay Samak](mailto:csamak@clemson.edu) or [:material-email: Tanmay Samak](mailto:tsamak@clemson.edu) if you do not see your team entry for more than 7 days after registering.

<div style="display: flex; justify-content: center;">
<iframe style="aspect-ratio: 16/8; width: 100% !important;" src="/../assets/images/competitions/2026 iros roboracer sim racing league/Map.html" title="Global Participation Map"  frameborder="0"></iframe>
</div>

<div style="display: flex; justify-content: center;">
<img src="/../assets/images/competitions/2026 iros roboracer sim racing league/Collage.png" title="Participating Organizations">
</div>

## Submission

Each team is expected to submit a containerized version of their autonomous racing software stack. Submissions for each phase of the competition will be handled separately.
</p>

!!! note
    We expect that upon running your submitted container, all the necessary nodes should start up (the `autodrive_devkit` API we have included as well as your team's racing stack). Once we hit the `Connection Button` on the `Menu Panel` of AutoDRIVE Simulator, the simulated vehicle should start running. Please make sure that you include all the necessary commands (for sourcing workspaces, setting environment variables, launching nodes, etc.) within the `entrypoint` script (`autodrive_devkit.sh` file) provided within the `autodrive_roboracer_api` container. Please do **NOT** use `~/.bashrc` or other means to automate the algorithm execution! Competition organizers should be able to start additional bash session(s) within your submitted container (without your codebase executing every time a new bash session is initialized) for data recording and inspection purposes. Also, make sure to add detailed instructions to your [Docker Hub repository overview](https://docs.docker.com/docker-hub/repos/manage/information#repository-overview), which explains how to download (specific `tag`) and run your container image step-by-step.

<p align="justify">
Use the secure form below to make your team's submission for Phase 1 (Qualification Round) of the RoboRacer Sim Racing League. Please fill in your team's name and add the link to your team's DockerHub repository containing the autonomous racing stack. If you are using a private repository, make sure to add <a href="https://hub.docker.com/u/autodriveecosystem">autodriveecosystem</a> as a <a href="https://docs.docker.com/docker-hub/repos/manage/access/#collaborators">collaborator to your repository</a>.
</p>

<div style="display: flex; justify-content: center;">
<a class="md-button" href="https://forms.gle/vD23wGS8JkmAZXt79"><span class="twemoji"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M6 2c-1.11 0-2 .89-2 2v16a2 2 0 0 0 2 2h4v-1.91L12.09 18H6v-2h8.09l2-2H6v-2h12.09L20 10.09V8l-6-6H6m7 1.5L18.5 9H13V3.5m7.15 9.5a.55.55 0 0 0-.4.16l-1.02 1.02 2.09 2.08 1.02-1.01c.21-.22.21-.58 0-.79l-1.3-1.3a.544.544 0 0 0-.39-.16m-2.01 1.77L12 20.92V23h2.08l6.15-6.15-2.09-2.08Z"/></svg></span> Phase 1 Submission Form</a>
</div>

!!! warning
    Phase 1 submission window will close on Sep 12, 2026 (anywhere on Earth). Please contact [:material-email: Chinmay Samak](mailto:csamak@clemson.edu) or [:material-email: Tanmay Samak](mailto:tsamak@clemson.edu) if you have any questions.

<p align="justify">
Use the secure form below to make your team's submission for Phase 2 (Final Race) of the RoboRacer Sim Racing League. Please fill in your team's name and add the link to your team's DockerHub repository containing the autonomous racing stack. If you are using a private repository, make sure to add <a href="https://hub.docker.com/u/autodriveecosystem">autodriveecosystem</a> as a <a href="https://docs.docker.com/docker-hub/repos/manage/access/#collaborators">collaborator to your repository</a>.
</p>

<div style="display: flex; justify-content: center;">
<a class="md-button" href="https://forms.gle/2FgnJR71FVQgqYXs5"><span class="twemoji"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M6 2c-1.11 0-2 .89-2 2v16a2 2 0 0 0 2 2h4v-1.91L12.09 18H6v-2h8.09l2-2H6v-2h12.09L20 10.09V8l-6-6H6m7 1.5L18.5 9H13V3.5m7.15 9.5a.55.55 0 0 0-.4.16l-1.02 1.02 2.09 2.08 1.02-1.01c.21-.22.21-.58 0-.79l-1.3-1.3a.544.544 0 0 0-.39-.16m-2.01 1.77L12 20.92V23h2.08l6.15-6.15-2.09-2.08Z"/></svg></span> Phase 2 Submission Form</a>
</div>

!!! warning
    Phase 2 submission window will close on Sep 19, 2026, 2026 (anywhere on Earth). Please contact [:material-email: Chinmay Samak](mailto:csamak@clemson.edu) or [:material-email: Tanmay Samak](mailto:tsamak@clemson.edu) if you have any questions.

## Results

**Phase 1: Qualification**

<!-- <p align="justify">
Phase 1 results will be posted here on Sep 14, 2026.
</p> -->

<p align="justify">
The following teams have qualified for the final time-attack race. Here are the official standings:
</p>

| RANK    | TEAM NAME                                         | RACE TIME       | COLLISION COUNT | ADJUSTED RACE TIME | BEST LAP TIME | VIDEO                                                      |
|:--------|:--------------------------------------------------|:----------------|:----------------|:-------------------|:--------------|:-----------------------------------------------------------|
| 01      | 👏 NTU DeepSpeed                                  | 49.83 s         | 0               | 49.83 s            | 4.94 s        | [:material-youtube: YouTube](https://youtu.be/6b5bHLbqUAE) |
| 02      | 👏 IDEA_LAB                                       | 60.99 s         | 0               | 60.99 s            | 6.07 s        | [:material-youtube: YouTube](https://youtu.be/WK5xj1RDr20) |
| 03      | 👏 Penguin                                        | 64.61 s         | 0               | 64.61 s            | 6.45 s        | [:material-youtube: YouTube](https://youtu.be/4mr_8VjdXIo) |
| 04      | 👏 Barq Racing                                    | 65.67 s         | 0               | 65.67 s            | 6.49 s        | [:material-youtube: YouTube](https://youtu.be/VXGDJ83rABE) |
| 05      | 👏 E-Rally                                        | 67.33 s         | 0               | 67.33 s            | 6.67 s        | [:material-youtube: YouTube](https://youtu.be/U5KW4IXUmXQ) |
| 06      | 👏 Team Proboticists                              | 70.72 s         | 0               | 70.72 s            | 6.97 s        | [:material-youtube: YouTube](https://youtu.be/-n7DCkgtirI) |
| 07      | 👏 Δ 2RQ                                          | 72.72 s         | 0               | 72.72 s            | 7.13 s        | [:material-youtube: YouTube](https://youtu.be/vywwS5f1miM) |
| 08      | 👏 bracavisionai                                  | 75.76 s         | 0               | 75.76 s            | 7.45 s        | [:material-youtube: YouTube](https://youtu.be/0VjGICS_iXU) |
| 09      | 👏 FirstName LastName                             | 81.76 s         | 0               | 81.76 s            | 8.12 s        | [:material-youtube: YouTube](https://youtu.be/MoZQZGa72W4) |
| 10      | 👏 Bhuna Khichuri Racers                          | 83.14 s         | 0               | 83.14 s            | 8.28 s        | [:material-youtube: YouTube](https://youtu.be/WM0gLjVay88) |
| 11      | 👏 CEM Navigators                                 | 74.28 s         | 1               | 84.28 s            | 7.32 s        | [:material-youtube: YouTube](https://youtu.be/xCh1lnijlKU) |
| 12      | 👏 Assiut Motorsport                              | 84.65 s         | 0               | 84.65 s            | 8.56 s        | [:material-youtube: YouTube](https://youtu.be/N1jWpVxhGCw) |
| 13      | 👏 Go-Go-Taro                                     | 85.81 s         | 0               | 85.81 s            | 8.49 s        | [:material-youtube: YouTube](https://youtu.be/R8SO2a5UQAI) |
| 14      | 👏 Autonomous Ground Vehicle                      | 77.82 s         | 1               | 87.82 s            | 7.53 s        | [:material-youtube: YouTube](https://youtu.be/5SDfZSe5TeQ) |
| 15      | 👏 MonacoF1                                       | 88.79 s         | 0               | 88.79 s            | 8.86 s        | [:material-youtube: YouTube](https://youtu.be/-PS2zfk9gSg) |
| 16      | 👏 Team Abhiyaan                                  | 92.56 s         | 0               | 92.56 s            | 9.10 s        | [:material-youtube: YouTube](https://youtu.be/rHwTpfnXqKM) |
| 17      | 👏 APEX                                           | 77.68 s         | 2               | 97.68 s            | 7.15 s        | [:material-youtube: YouTube](https://youtu.be/4JTGNXce3B8) |
| 18      | 👏 Penn RoboRacer                                 | 99.99 s         | 0               | 99.99 s            | 9.98 s        | [:material-youtube: YouTube](https://youtu.be/_MWT70sz4yI) |
| 19      | 👏 Cedric Hollande                                | 70.35 s         | 3               | 100.35 s           | 6.80 s        | [:material-youtube: YouTube](https://youtu.be/zHlSoMopQDs) |
| 20      | 👏 Light Year                                     | 105.02 s        | 0               | 105.02 s           | 10.41 s       | [:material-youtube: YouTube](https://youtu.be/Fj-lAUdmkb0) |
| 21      | 👏 Sagol                                          | 101.41 s        | 1               | 111.41 s           | 9.24 s        | [:material-youtube: YouTube](https://youtu.be/PmnYJv7aj-U) |
| 22      | 👏 UNISAFE                                        | 103.85 s        | 1               | 113.85 s           | 9.03 s        | [:material-youtube: YouTube](https://youtu.be/OKz0wwIJLuk) |
| 23      | 👏 YallaAE                                        | 116.43 s        | 0               | 116.43 s           | 11.52 s       | [:material-youtube: YouTube](https://youtu.be/jS3z2M8HY5g) |
| 24      | 👏 rulim                                          | 117.05 s        | 0               | 117.05 s           | 11.70 s       | [:material-youtube: YouTube](https://youtu.be/0d8zzm7k93s) |
| 25      | 👏 FEBAuto                                        | 82.26 s         | 4               | 122.26 s           | 7.91 s        | [:material-youtube: YouTube](https://youtu.be/NDaRrZxr5w0) |
| 26      | 👏 Innomer                                        | 124.42 s        | 0               | 124.42 s           | 12.13 s       | [:material-youtube: YouTube](https://youtu.be/VN0t_I_IcLY) |
| 27      | 👏 SpaceRacer                                     | 150.30 s        | 0               | 150.30 s           | 14.78 s       | [:material-youtube: YouTube](https://youtu.be/Z4gfGT0fHGc) |
| 28      | 👏 Siga Siga Racing Team                          | 181.55 s        | 0               | 181.55 s           | 17.84 s       | [:material-youtube: YouTube](https://youtu.be/biNpgaX0ZOo) |
| 29      | 👏 We ain't slippin                               | 192.02 s        | 0               | 192.02 s           | 19.01 s       | [:material-youtube: YouTube](https://youtu.be/bF0MaPKz2ac) |
| 30      | 👏 armoured_alpha                                 | 205.28 s        | 0               | 205.28 s           | 20.45 s       | [:material-youtube: YouTube](https://youtu.be/aBkiL2ufMQw) |
| 31      | 👏 ASUF1Tenth                                     | 257.88 s        | 0               | 257.88 s           | 25.69 s       | [:material-youtube: YouTube](https://youtu.be/aHBT8LVIAHU) |
| 32      | 👏 F1A                                            | 317.90 s        | 0               | 317.90 s           | 31.78 s       | [:material-youtube: YouTube](https://youtu.be/18iBLA-QVgk) |

**Phase 2: Competition**

<!-- <p align="justify">
Phase 2 results will be posted here on Sep 21, 2026.
</p> -->

<p align="justify">
The following teams successfully finished the final time-attack race. Here are the official standings:
</p>

| RANK    | TEAM NAME                       | RACE TIME       | COLLISION COUNT | ADJUSTED RACE TIME | BEST LAP TIME | VIDEO                                                      |
|:--------|:--------------------------------|:----------------|:----------------|:-------------------|:--------------|:-----------------------------------------------------------|
| 01      | 🥇 Siga Siga Racing Team       | 71.82 s         | 0               | 71.82 s            | 7.16 s        | [:material-youtube: YouTube](https://youtu.be/c5bTv4Co2Fw) |
| 02      | 🥈 NTU DeepSpeed               | 72.26 s         | 0               | 72.26 s            | 7.19 s        | [:material-youtube: YouTube](https://youtu.be/K-urCg49llM) |
| 03      | 🥉 rulim                       | 73.97 s         | 0               | 73.97 s            | 7.33 s        | [:material-youtube: YouTube](https://youtu.be/k-1vhhQPTEE) |
| 04      | 👏 UNISAFE                     | 81.39 s         | 0               | 81.39 s            | 7.96 s        | [:material-youtube: YouTube](https://youtu.be/4oMz1iUZk9M) |
| 05      | 👏 Barq Racing                 | 83.18 s         | 0               | 83.18 s            | 8.30 s        | [:material-youtube: YouTube](https://youtu.be/ADctAPOv2S4) |
| 06      | 👏 IDEA_LAB                    | 85.23 s         | 0               | 85.23 s            | 8.50 s        | [:material-youtube: YouTube](https://youtu.be/GuCs3-cd6N0) |
| 07      | 👏 Team Abhiyaan               | 87.39 s         | 0               | 87.39 s            | 9.72 s        | [:material-youtube: YouTube](https://youtu.be/FraBDOSOh8E) |
| 08      | 👏 MonacoF1                    | 95.14 s         | 0               | 95.14 s            | 9.49 s        | [:material-youtube: YouTube](https://youtu.be/rjbfFuLQU6s) |
| 09      | 👏 Penguin                     | 95.83 s         | 0               | 95.83 s            | 9.55 s        | [:material-youtube: YouTube](https://youtu.be/9gvbh8nVaTo) |
| 10      | 👏 bracavisionai               | 97.46 s         | 0               | 97.46 s            | 9.51 s        | [:material-youtube: YouTube](https://youtu.be/SM1zvwlNI-g) |
| 11      | 👏 CEM Navigators              | 102.84 s        | 0               | 102.84 s           | 10.16 s       | [:material-youtube: YouTube](https://youtu.be/3ASFR_TG36c) |
| 12      | 👏 Team Proboticists           | 106.85 s        | 0               | 106.85 s           | 10.65 s       | [:material-youtube: YouTube](https://youtu.be/7C2Ki1FCLJQ) |
| 13      | 👏 E-Rally                     | 97.25 s         | 1               | 107.25 s           | 9.61 s        | [:material-youtube: YouTube](https://youtu.be/L14OyylN4LQ) |
| 14      | 👏 Penn RoboRacer              | 107.77 s        | 0               | 107.77 s           | 10.73 s       | [:material-youtube: YouTube](https://youtu.be/Lam23LOLc3A) |
| 15      | 👏 Assiut Motorsport           | 103.19 s        | 1               | 113.19 s           | 10.07 s       | [:material-youtube: YouTube](https://youtu.be/STZmzL0Kolc) |
| 16      | 👏 FEBAuto                     | 121.16 s        | 0               | 121.16 s           | 12.01 s       | [:material-youtube: YouTube](https://youtu.be/W50-92x3eCM) |
| 17      | 👏 APEX                        | 111.53 s        | 1               | 121.53 s           | 10.59 s       | [:material-youtube: YouTube](https://youtu.be/Fm4IZgsiUVQ) |
| 18      | 👏 Innomer                     | 132.47 s        | 0               | 132.47 s           | 13.17 s       | [:material-youtube: YouTube](https://youtu.be/BIlArTY_ino) |
| 19      | 👏 Go-Go-Taro                  | 134.74 s        | 0               | 134.74 s           | 13.12 s       | [:material-youtube: YouTube](https://youtu.be/qvzYkXsSF9M) |
| 20      | 👏 Bhuna Khichuri Racers       | 136.92 s        | 0               | 136.92 s           | 13.67 s       | [:material-youtube: YouTube](https://youtu.be/zKlut8ZVDSQ) |
| 21      | 👏 Δ 2RQ                       | 148.02 s        | 0               | 148.02 s           | 14.59 s       | [:material-youtube: YouTube](https://youtu.be/_87T5QgHF88) |
| 22      | 👏 We ain't slippin            | 140.77 s        | 3               | 170.77 s           | 13.40 s       | [:material-youtube: YouTube](https://youtu.be/9aFrV1_10dI) |
| 23      | 👏 ASUF1Tenth                  | 169.63 s        | 1               | 179.63 s           | 16.81 s       | [:material-youtube: YouTube](https://youtu.be/KRFx15BwbTI) |

## Summary

<!--<p align="justify">
A summary video will be posted here after the competition.
</p> -->

<div style="display: flex; justify-content: center;">
<iframe style="aspect-ratio: 16/9; width: 100% !important;" src="https://www.youtube.com/embed/-XfvJyoSP84?si=_kTkct1v0x3sGE12" title="RoboRacer Sim Racing League @ IROS 2026" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>
