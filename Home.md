
# MTTD, MTTR and Beyond: The SOC Metrics That Actually Measure Performance

Every security operations center has a dashboard. Most of them are full of numbers. And yet, when a leadership team asks a simple question, 
"Are we getting better at catching and stopping attacks?", many SOC managers find themselves hesitating.
That hesitation is understandable. Metrics are easy to collect and surprisingly hard to interpret. A shorter response time can mean a sharper team, or it can mean analysts are closing tickets too quickly. A low alert count can signal a healthy environment, or a blind spot nobody has noticed yet.
This post walks through the SOC metrics and KPIs that tell you something real: how to measure detection and response speed, how to read false positive rates with care, how to understand your coverage across the kill chain, and, most importantly, how to turn all of it into steady improvement. No one is being graded here. The point is to see clearly so the people doing hard work can do it with better support.

**Why the numbers matter, and why they can mislead**

A SOC is a mix of people, process and technology. Metrics are how we describe how those three parts work together. Used well, they help you:
• Spot where analysts are stretched thin before burnout sets in
• Justify investment in tooling, training or staffing with evidence
• Show the business that security operations are improving, not just busy
• Catch drift: detections that quietly stopped working, or playbooks nobody follows anymore

Used poorly, they create the wrong incentives. If analysts are judged only on how fast they close alerts, they will close alerts fast. A good metrics program measures outcomes and quality, not just activity.
Detection speed: Mean Time to Detect (MTTD)
**What it is:** The average time between the start of malicious activity and the moment your SOC identifies it.
**Why it's tricky: **The starting point, when an attacker actually got in, is often unknown until an investigation is complete. Many teams therefore measure from the earliest known event, and refine the figure once the incident is closed. That is a perfectly reasonable approach, as long as you apply it consistently.

**How to measure it well:**
• Define "start" and "detected" clearly, and write the definitions down so every analyst uses the same ones.
• Report the median alongside the mean. A single long-dwelling intrusion can distort an average and hide the fact that most incidents are caught quickly.
• Break it down by severity, attack type and data source. A fast MTTD for phishing says little about how you would fare against a slow, quiet credential-based intrusion.

**How to benchmark it**: Published industry figures vary widely depending on the sample, the region and how dwell time is defined, so treat them as rough reference points rather than targets. The most useful benchmark is usually your own trend over time, plus a comparison against recognized frameworks. Exercises such as purple team simulations can also give you a controlled way to measure how long it takes to notice known techniques.

### **Response speed**: Mean Time to Respond (MTTR)

**What it is**: 
The average time from detection to a defined response milestone. The word "respond" is where teams most often talk past each other. It can mean acknowledge, contain, eradicate or fully recover.

A more useful approach: Split MTTR into stages.

• Time to acknowledge: how long an alert waits before a human looks at it
• Time to triage: how long it takes to decide whether it is real
• Time to contain: how long until the threat can no longer spread
• Time to recover: how long until the business is back to normal

When you look at the stages separately, bottlenecks become obvious. A slow overall MTTR might turn out to be a handoff problem between shifts, an approval step that adds hours, or a playbook that has too many manual steps. Each of those has a different fix, and none of them is about analysts working harder.
A note of caution: Never let MTTR become a pressure number on individuals. Rushed containment decisions can cause outages, and rushed investigations can miss the real scope of an incident.
False positives and alert fatigue
Few things wear a SOC team down like a stream of alerts that lead nowhere. Over time, it trains people to expect noise, which is exactly when real threats slip through.

### **What to track:**
• False positive rate: the share of alerts that turn out to be benign
• Alerts per analyst per shift: a simple, honest view of workload
• Alert-to-incident ratio: how many alerts it takes to produce one genuine incident
• Top noisy detections: often a small number of rules produce most of the noise

### **How to read it:**
 A false positive rate that is too high wastes attention. But a rate that is suspiciously close to zero can be a warning sign too. It may mean rules are tuned so tightly that they miss real activity. The goal is not to eliminate false positives. It is to make sure each alert is worth a person's time.

### **One practical habit:**

Review your noisiest ten detections every month. Tune, suppress with documented justification, or retire them. Small, regular tuning beats an occasional large cleanup.
Detection coverage across the kill chain
Speed metrics tell you how fast you act on what you see. Coverage metrics tell you how much you can see in the first place.

**An attack unfolds in stages**: initial access, execution, persistence, privilege escalation, lateral movement, data theft or impact. A SOC that is strong at one stage and blind at another has a gap that a determined attacker will eventually find.

### **How to measure it:**
• Map detections to a framework. MITRE ATT&CK is the most common choice, and it lets you see which techniques have at least one working detection and which have none.
• Check data source coverage. A detection is only as good as the logs behind it. Which endpoints, cloud workloads, identity systems and network segments actually send telemetry?
• Validate, don't assume. A rule that exists is not the same as a rule that fires. Test detections through simulations or purple team exercises and record the results.
• Weight by relevance. Not every technique matters equally to every organization. Prioritize based on your industry, your assets and the threats you realistically face.
The result is not a score to be proud of or embarrassed by. It is a map showing where to invest next.
Beyond the big four: other metrics worth watching

**A few additional indicators round out the picture:**
• Escalation accuracy: how often tier-1 escalations are confirmed as real by tier 2
• Playbook and automation usage: how much routine work is handled consistently, and how much still depends on individual memory
• Analyst workload and retention: a quiet but critical signal of SOC health
• Post-incident improvement rate: how many lessons learned turn into completed fixes
• Reopened incidents: a sign that containment or investigation may have been incomplete
Turning numbers into improvements
Measuring is only half the job. Here is a simple, human-sized way to turn metrics into progress.

1. Pick a small set. Five to eight metrics, each with a clear definition and an owner. More than that and the dashboard becomes decoration.
2. Establish a baseline. Collect two or three months of data before setting targets. Targets set without a baseline tend to be guesses.
3. Look for the bottleneck, not the culprit. When a number is off, ask what in the process makes it hard to do better. Most of the time, the answer is a workflow, a tool or a missing piece of context.
4. Make one change at a time. Tune a rule set, automate a repetitive enrichment step, or clarify an escalation path, then watch what happens to the numbers.
5. Review on a regular rhythm. A monthly operational review and a quarterly leadership summary work well for many teams.
6. Tell the story, not just the figures. Leadership responds to context: what changed, what it cost, what it prevented, what comes next.
7. Celebrate progress. SOC work is often invisible when it goes right. Recognizing improvement matters to morale.

### **When an outside perspective helps**
Sometimes the hardest part is stepping back far enough to see your own operation clearly. Definitions drift, dashboards grow, and everyone is too busy responding to alerts to question whether the right things are being measured.
That is where a structured SOC assessment can help. [Futurism Security's SOC assessment services](https://www.futurismsecurity.com/services/soc-assessment-services/) look at a SOC's people, processes and technology together, covering performance metrics such as MTTD and MTTR, alert fatigue and false positive rates, and threat detection efficacy across the kill chain. The assessment benchmarks maturity against frameworks such as MITRE ATT&CK, NIST CSF and CIS Controls, and results in prioritized recommendations and a phased roadmap tailored to your industry, compliance needs and budget.
Whether you work with an external partner or run the review yourself, the principle is the same: measure honestly, interpret kindly, and improve steadily.

### **Key takeaways**
• MTTD and MTTR are useful, but only when clearly defined and broken into stages.
• Pair averages with medians, and always look at the distribution.
• A healthy false positive rate is about respecting analysts' attention, not chasing zero.
• Kill chain coverage shows what you can see. Validate it with testing.
• The best SOC metrics and KPIs lead to a conversation and an action, not just a chart.
• Behind every metric is a team of people. Improve the system around them, and the numbers tend to follow.
Curious how your SOC measures up? A conversation with a SOC specialist is a good place to start. [Get in touch with Futurism Security](https://www.futurismsecurity.com/contact-us/) to learn more.