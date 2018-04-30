#+TITLE:       Simula Scenario Analysis
#+AUTHOR:      George Singer
#+DATE:        2018-04-30
#+EMAIL:       george.w.singer@gmail.com
#+OPTIONS:     H:10 num:nil toc:nil todo:nil prop:t
#+SUBTITLE:    (From the Perspective of an Investor)

#+BEGIN_abstract
Here we present Simula from the perspective of an angel investor. Ten mutually exclusive outcomes for Simula are outlined (starting with failure, and in ascending order of valuation). Each scenario is assigned a probability and an estimated valuation, with the final outcome representing the "error scenario" (capturing the event that something unexpected happens). The last section calculates Simula's expected value.

The purpose of this document is to communicate the following things to potential investors: (i) Simula's team is aiming high: we are specifically reaching for a $10B+ outcome; (ii) we have definite plans for the long-term future; (iii) our thinking is nevertheless probabilistic, and tries to be open-minded to a full range of scenarios (including the unexpected).
#+END_abstract

Here we analyze Simula from the perspective of an outsider (i.e., an investor). The scenarios proceed from worst case to best case.

* Scenario 1: Simula fails to launch MVP.
  :PROPERTIES:
  :Probability: 0.33
  :Outcome:  0
  :END:

- MVP difficulties (or future technical issues) never get solved.
# - Founders get rich doing something else (i.e., crypto investments) and lose motivation towards the big/meaningful goals (bad).
- Team issues cause us to give up.
  - Fundraising stagnates 
# ; David gets frustrated with low pay and leaves.
#  - George/Trey run out of money.
- Immediate competition causes us to give up (unlikely).
- Team pivots to something else ("graceful exit"; also unlikely).
* Scenario 2: Simula is a fringe success.
  :PROPERTIES:
  :Probability: 0.2
  :Outcome:  0.001
  :END:
** VR fails to take off within the next 5 years.
  - VR remains too expensive for too long
    - Unlikely since AI, crypto-mining, and gaming industries are all pressuring improvements to GPUs
  - VR will need a prohibitive amount of technological improvement before it can take off (i.e., headsets need to become significantly less bulky; resolution needs to improve by too large a margin). 
** VR takes off, but Simula remains fringe.
  - VR ∩ Linux remains fringe
    - 2D Apps: Network effects from Windows/Apple/Android platforms will dominate in VR.
    - 3D Apps: Windows/Apple/Android will develop 3D work apps before Simula.
    - Linux driver support is historically worse than Windows
    - Linux ∩ VR is tiny (in 2018); if Simula itself cannot change this, then the monetary value derived solely from products and services using Simula will also be tiny [fn:1]
  - VR ∩ Linux takes off, but Simula is out-competed by another entity.
    - Simula team lacks execution speed.
    - Simula is forkable, and lacks open-source durability.
    - Startup competition
      - Abandoned projects: Motorcar, Ibex
      - New projects: SafeSpaces
      - VC backed companies: Magic Leap (appears to be making its own VR OS)
      - Windows-based projects: BigScreen, Virtual Desktop, etc.
    - Corporate competition
      - Microsoft Holographic
      - Valve (i.e., SteamVR evolves into a viable VR Desktop environment)
      - Facebook/Oculus (i.e., Oculus Desktop)
      - Google/Android (i.e., Google Daydream evolves into a viable VR Desktop environment)
      - Cannonical (i.e., Cannonical develops a VR window manager for Ubuntu)
  - VR ∩ Linux takes off, but Simula is bought by another entity.

[fn:1] David Kraeutmann provides some additional counter-points to this scenario:

#+BEGIN_QUOTE
- Linux has tighter integration with alternative WMs than Windows
- Power users are more likely to use Linux /and/ Simula, and benefit a lot from the added screen space
- [Simula will foster] more goodwill with the community [being] open source, etc
#+END_QUOTE

** VR takes off, but Simula's thesis that VR will be a major office work platform is incorrect. 
[[https://en.wikipedia.org/wiki/Worse_is_better]["Worse is better"]]:
      - *Screen real estate.* Consumers will get rapidly decreasing gains to marginal utility for increased screen real estate; dual monitors are enough, and the fact that VR Desktop gives a user 10x the screen real estate won't matter.
      - *Freedom.* Consumers won't care that working in VR allows them more freedom to (physically) move around while working; VR headset portability won't matter to them either.
      - *Immersion.* VR's work focus/immersion factor won't matter to consumers.
      - *Headset friction.* Headset friction (i.e., the friction of having to mount and unmount an HMD just to access your OS) will prohibit VR Desktops from taking off.
      - *Text resolution.* Good VR text resolution will be too hard to achieve within the next 2-10 years; without good VR text resolution, VR Desktop will fail to take off.

* Scenario 3: Simula is successful as a platform, but fails to capture much value.
  :PROPERTIES:
  :Probability: 0.05
  :Outcome:  0.5
  :END:
- Simula is successful as a non-fringe software project (with more than 1MM users), but still fails to capture much value.
    + *High costs.* Simula dumps profits into failed future projects, eating away profits. (Ex: Cannonical had $126M in 2017 revenue but -$521K in profit).
    + *Durability failure.* Simula loses to latent competition, despite being a successful project.
- We have specific business model ideas for how to capture value; so this scenario seems unlikely.
* Scenario 4: Simula sells proprietary apps on its own platform.
  :PROPERTIES:
  :Probability: 0.01
  :Outcome:  0.5
  :END:
1. Simula platform is successful, leading to an influx of new Linux VR office apps.
2. Simula monetizes by making proprietary apps on its own platform.
   - Analogy: Android is free; Google apps are proprietary.
3. This scenario assumes we are unable to control an app marketplace.
* Scenario 5: Simula becomes a license distributor.
  :PROPERTIES:
  :Probability: 0.025
  :Outcome:  1.0
  :END:
1. Simula becomes successful as a VR platform.
2. Simula monetizes by offering a dual license bundle: (i) free license for private usage; (ii) fee-based license for commercial/team usage.
   - This causes an antogonistic relationship between Simula and manufacturers/corporate users.
   - Fights Simula's growth engine: manufacturers should be maximally incentivized to install Simula on their HMDs.
   - Feels like an outdated business model.
   - We don't plan to do this; it's hard to see how it's better than other options.
* Scenario 6: Simula becomes a service provider for its own platform (i.e., RedHat model).
  :PROPERTIES:
  :Probability: 0.02
  :Outcome:  1.0
  :END:
1. Simula becomes successful as a VR platform.
2. Simula monetizes by offering paid technical support for large users (i.e., corporations, manufacturers).
   - Similar to RedHat (~$2B valuation) business model
   - This model incentivizes creating complicated software.
   - Service-based business models are also hard to scale.
   - We don't plan to do this; it's hard to see how it's better than other options.
* Scenario 7: Simula becomes an advertising platform.
  :PROPERTIES:
  :Probability: 0.05
  :Outcome:  1.0
  :END:
1. Simula becomes a successful VR platform.
2. Simula monetizes via advertising.
   - Ex1: Charge businesses for default app status (i.e., JanusVR pays Simula to be the default VR browser).
   - Ex2: Show Amazon affiliate links when users search the OS for apps (this is how Cannonical monetizes Ubuntu).
   - Ex3: Simula advertises/sells "VR real estate" (see, i.e., Decentraland).
* Scenario 8: Simula launches a (potentially blockchain-based) marketplace.
  :PROPERTIES:
  :Probability: 0.01
  :Outcome:  10.0
  :END:
1. Simula as a platform is successful, leading to an influx of new Linux VR office apps.
2. Simula monetizes by creating a (potentially blockchain-baesed[fn:1]) marketplace for VR apps.
   - Simula will start this marketplace by first making its own VR office applications. It will then need a strategy to attract other distributors to its platform.
   - If Simula creates a centralized marketplace, stakeholders will take a percentage of all app sales.
   - If Simula creates a decentralized marketplace, stakeholders will own tokens that increase in value as the marketplace grows.
   - In either case, Simula takes a fraction of the entire VR app market, giving it a valuation upper bound comparable to, i.e., the Android/Apple app stores.

# [fn:1] While we're enthusiastic about blockchain technology, it's not clear how a decentralized/blockchain-based marketplace offers any advantage to stakeholders (aside from the relative ease of raising money) over a centralized marketplace. More thought needs to be put into the advantages/disadvantages of blockchain-based business models.
* COMMENT Scenario 9 (Fantastical): Simula becomes the next Apple.
  :PROPERTIES:
  :Probability: 0.025
  :Outcome:  100.0
  :END:
1. Simula as a platform is successful, leading to an influx of new Linux VR office apps.
2. Simula captures value via a (potentially decentralized) marketplace.
3. Simula then expands by distributing its own hardware (i.e., standalone HMDs and/or other innovative products that integrate with Simula OS). Product ideas:
   - Standalone HMDs
   - BCI input devices (i.e., EEG "caps" that allow people to think-type at speeds comparable to QWERTY keyboards)
   - VR haptic accessories
   - Anything else that furthers Simula's long-term vision: allowing people to be more productive on portable HMDs than they were on Desktops.
4. From this, Simula becomes the next major computing platform to compete with Apple, Microsoft, etc.
** COMMENT Capture
# "Simula becomes the next Apple", in the sense that it becomes the next major computing platform to compete with Apple, Microsoft, etc.
4. This can only happen if Simula itself becomes a successful platform from which we can keep innovating on for the "next computer" that allows someone to walk around and use a computer
5. Original vision: I want to be able to walk around outside NYC and be just as productive as I am in my office on my QWERTY
6. AR, EEG, etc
* Scenario ε 
  :PROPERTIES:
  :Probability: 0.19
  :Outcome:  0
  :END:
 # Scenario 7: Successful and capture value via unknown business model.
- This is the error scenario, where Simula captures value in unforeseen ways.
# - For calculation purposes we assume this scenario has $0 of expected value.
* COMMENT Simula's Expected Value

#+NAME: Probabilities
| Scenario # | Probability | Valuation Estimate ($B) | Expected Value ($B) |
|------------+-------------+-------------------------+---------------------|
|          1 |        0.33 |                       0 |                0.00 |
|          2 |         0.2 |                   0.001 |                0.00 |
|          3 |        0.05 |                     0.5 |                0.03 |
|          4 |        0.01 |                     0.5 |                0.01 |
|          5 |       0.025 |                       1 |                0.03 |
|          6 |        0.02 |                       1 |                0.02 |
|          7 |        0.05 |                       1 |                0.05 |
|          8 |         0.1 |                      10 |                1.00 |
|          9 |       0.025 |                     100 |                2.50 |
|          ε |        0.19 |                       0 |                0.00 |
|------------+-------------+-------------------------+---------------------|
|    Totals: |        1.00 |                         |                3.64 |
#+TBLFM: $4=$2*$3;%.2f::@12$2=vsum(@2..@11);%.2f::@12$4=vsum(@2..@11);%.2f

Right now, Scenario 8 and 9 are dominating this EV calculation

#+BEGIN_SRC gnuplot :var  data=Probabilities :file dist.png :export results
set title "Simula Scenario Analysis"
set style data histogram
set xlabel "Scenario #"
set ylabel "Probability Mass"
set auto x
set autoscale y
#set yrange [0:]
set style fill solid 1.0
set terminal png size 800,600
plot data using 2:xtic(1) notitle
#+END_SRC

#+RESULTS:
[[file:dist.png]]
