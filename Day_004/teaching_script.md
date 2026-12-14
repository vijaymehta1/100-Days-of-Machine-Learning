# Day 4 — "Unsupervised + Reinforcement Learning in Depth"
## 100 Days of Machine Learning — Day 4 (English narration, ~55-60 min, zero code)
## Division rule: one day = one hour; load flexes with explanation time. Recap max 30 sec; nothing re-taught from earlier days. Concept first, maths light: no formulas today.

=== s20a ===


Hello, and welcome back to Day 4 of 100 Days of Machine Learning. Thirty seconds of recap, then new ideas only. On Day 3 you met supervised learning in depth: the machine studies examples that already carry the right answer, and it learns to predict that answer for new examples. That is all we carry forward. Today, the two types that have no answer key at all. Unsupervised learning must find groups hiding in the data by itself. Reinforcement learning must learn from rewards, points for good moves and penalties for bad ones. Two types, no answer key. By the end of today, you will see exactly how both of them learn. No code today. This is a pure concept day, and we will build every idea with pictures first. Think of today as meeting two new teachers. One teacher says nothing and lets you discover the pattern yourself. The other teacher only keeps score, and lets the score teach you.

=== s20b ===


Here is how today fits together, so you always know where we are. Part A: unsupervised learning in depth. We will sort a mixed basket, watch customer dots fall into natural groups, learn how to judge the number of groups by eye, and meet two more ideas: things bought together, and squashing many columns into a map you can see. Part B: reinforcement learning in depth. A dog, a small grid game, and one simple loop: act, get a reward or a penalty, and slowly behave better. Part C: all three types side by side, real scenarios you will classify live with me, a quiz, and your assignment. Keep one question in your pocket all day: if nobody gives the right answer, where does the learning come from? And do not worry about remembering every term the first time you hear it. Each term will arrive attached to a picture, and the picture will carry the meaning for you.

=== s21a ===


Start with a picture from daily life. Imagine a big mixed basket dumped on your table: socks, shirts, towels, books, toys, everything tangled together. Nobody gives you a list. Nobody says what the correct piles are. Yet you start sorting, and within minutes you have made piles that make sense: clothes here, books there, toys in the corner. How did you do it? You looked for things that are alike, and you put alike things together. That is exactly the situation of unsupervised learning. The data arrives with no labels, no right answers, no answer key. And still, structure is hiding inside it, waiting to be found. The machine's job is to find that structure, the way you found the piles in the basket. Notice that you did not need a teacher to sort that basket. Similarity did the teaching: socks look like socks, books feel like books, and your hands followed those likenesses almost automatically.

=== s21b ===


Now let us say it cleanly. Unsupervised learning means learning from data that has no labels. Remember, a label is the right answer attached to an example, like the word placed or not placed next to a student. In unsupervised learning, that answer column simply does not exist. So the machine cannot learn to predict an answer. Instead, it asks a different question: what patterns are already hiding in this data? Which examples look alike? Which things appear together? Can this messy data be drawn as a simple map? Notice the shift. Supervised learning predicts. Unsupervised learning discovers. And discovery is not a weaker kind of learning. Sometimes nobody on Earth knows the answer yet, and discovery is the only honest first step. Here is a test you can apply anywhere. If you can point to the answer column in the data, it is probably supervised. If that column is missing, you are in unsupervised territory.

=== s21c ===


The most famous unsupervised idea is called clustering, and clustering simply means finding natural groups. Let us meet it with customers of a shop. Every customer becomes one dot on the screen. Left to right is how much they spend. Bottom to top is how often they visit. Watch the dots appear. Notice: every dot is the same grey colour, because nobody has labelled these customers. There is no column saying who is rich, who is careful, who loves a sale. We only have behaviour: spending and visits. And yet, look closely. The dots are not spread evenly like spilled salt. They gather in some places and leave other places empty. Those gatherings are the groups. Your eyes can already see them. Each dot is one real person reduced to two honest numbers. That reduction is a choice we made, and later you will see why the choice of columns quietly controls everything that follows.

=== s21d ===


Before we group anything, we need one plain idea: similarity. Two customers are similar when their behaviour is close: similar spending and similar visits. On our picture, similar customers sit close to each other as dots. Customers who behave very differently sit far apart. That is the whole secret, and there is no formula hiding behind it today: closeness on the picture means similarity in behaviour. Watch the two dots on the left: they are neighbours, so those customers are alike. Now watch the long line across the screen: those two customers live in different worlds. Every clustering method you will ever meet is built on this one idea. Group the close dots together, and keep the far dots apart. Similarity also depends on what you measure. Two customers can be close in spending but far in visits, and then they are not truly alike. Good clustering respects every column you care about.

=== s21e ===


Now watch what happens when we let the groups reveal themselves. The grey dots slowly take colours. Down here, a group that spends little and visits rarely: let us call them budget shoppers. Up here, a group that visits very often but still spends little each time, waiting for offers: the bargain hunters. And over here, high spending, regular visits: the premium customers. Three groups, and remember, nobody told the machine these names, or even that three groups exist. The machine only saw dots and distances between dots. The groups were already there, hiding in the behaviour. This is clustering: the machine finds the natural groups, and we humans look at each group and give it a name that makes sense. Look at the empty spaces too, because they speak. Almost nobody spends a lot and visits almost never, and that empty corner tells the shop something real about its customers.

=== s21f ===


How does a machine decide which dot belongs to which group? Here is the intuition, in plain words. Imagine the heart of each group: one typical customer standing in the middle of the group, like the centre of a circle of friends. Every other dot asks a simple question: which heart am I closest to? And it joins that group. Watch the dashed lines: each dot connects to its nearest heart. That is the core intuition behind clustering. There is a famous method built exactly on this centre idea, and you will learn it properly, step by step, in Phase 6 of this course. Today, hold only the picture: groups have hearts, and dots join the nearest heart. The heart of a group is not always a real customer. It is more like the average mood of the group, a reference point that every member can be compared against.

=== s21g ===


Here is a question students always ask: who decides how many groups there are? Honest answer: often, we do, and we judge by eye and by purpose. Watch the same dots grouped three different ways. With two groups, the picture is simple, but budget shoppers and bargain hunters get mixed into one pile, and they behave quite differently. With three groups, each pile looks clean and tells a clear story. With five groups, the piles start splitting into tiny pieces that may mean nothing at all. Same data, three different stories. There is no magic number written in the data. Choosing the number of groups is a judgement call, and later in the course you will learn tools that help you judge. Today, train your eye. Try this with your own class sometime. Group students by study habits into two piles, then three, then five, and feel how the story changes each time you change the number.

=== s21h ===


Let us think about that judgement a little more, because it is where beginners go wrong. Too few groups, and you merge people who should be treated differently. Too many groups, and you invent differences that are not real, like splitting one family into three because of tiny habits. So ask: what will I do with these groups? If the shop can only design two kinds of offers, two groups may be enough. If it can design five, maybe five groups earn their keep. The right number is the number that is useful and honest at the same time. Pause and think: a hospital groups patients to plan wards. Would two groups be enough, or would that hide dangerous differences? There is no single answer, and that is the point. A useful habit is to ask what decision each group will drive. If two groups would receive exactly the same treatment, they may not need to be separate groups at all.

=== s21i ===


Groups are only useful if they change what we do, so let us use our three customer groups. The shop now designs a different offer for each group. Budget shoppers get simple, honest low prices, because price is why they come rarely and carefully. Bargain hunters get sale alerts and coupons, because they visit often and wait for the right moment to buy. Premium customers get early access to new products and faster service, because they value quality and time more than discounts. One message for everybody would have pleased nobody. Three messages, each fitted to a group, work far better. This is why companies love clustering: it turns one confusing crowd into a few clear audiences. The groups were discovered, not labelled, and they already earn money. The same idea works far beyond shops. Hospitals group patients, schools group learners who need similar support, and music apps group listeners, all so that one generic treatment becomes several fitting ones.

=== s21j ===


Pause and think, and answer before I do. A new customer walks in. She visits the shop almost every day, but she spends very little each time, and she only buys when there is a discount. Which group does she belong to: budget shoppers, bargain hunters, or premium customers? Picture her dot. Visits are high, so she sits near the top. Spending is low, so she sits on the left. That corner belongs to the bargain hunters. Notice what you just did: you placed a new dot and asked which group's heart it is closest to. That is exactly how a clustering system treats a new customer. No label was needed, no answer key was opened. Closeness decided. If you got that right, you already understand clustering better than most people who memorise definitions. And notice she was not forced into a group by a rule somebody wrote. Her behaviour placed her, which is why clustering can welcome a completely new customer without any new labels.

=== s21k ===


Clustering is one unsupervised idea. Here is a second one, and you have seen it in every online shop: people who bought this also bought that. This is called association, which simply means finding things that appear together. Picture a supermarket bill. Bread and butter keep showing up on the same bills, again and again. Milk and cereal travel together. Chips and cold drinks travel together. Nobody labelled these pairs. The pattern is hiding in thousands of ordinary bills, and the machine's job is to notice which items keep meeting each other. Once the shop knows, it can place butter near the bread, or suggest it at the right moment. Discovery again: no answer key, just a pattern that was always there. Your own basket probably contains such pairs. Tea and sugar, notebook and pen, phone and cover: your habits have been writing these associations quietly for years, one bill at a time.

=== s21l ===


Let us count it by hand, slowly, because the counting is the whole idea. Imagine one hundred shopping bills. Bread appears on sixty of them. Now look only at those sixty bread bills: on forty-five of them, butter is there too. So when bread is in the basket, butter usually follows. Compare that with a random item, say shampoo, which appears with bread only rarely. Bread and butter are associated; bread and shampoo are not. That simple comparison, how often do they meet versus how often would they meet by luck, is the heart of association. The famous methods later will count this carefully for millions of bills. But the idea you need today fits in one line: things that keep appearing together are telling you a story. Be careful with one trap here. Two very popular items will meet often just because both are popular. Association must beat that background luck before it deserves your trust.

=== s21m ===


Third unsupervised idea, and this one sounds scary, so we will make it friendly. Real data often has far too many columns: a customer described by fifty numbers, a photo described by millions of tiny dots. You cannot draw fifty columns on a screen, and you cannot see patterns in them. So we squash. We take the many columns and press them down into a simple map with just two directions, left-right and up-down, keeping as much of the original pattern as we can. Think of compressing a big photo into a small file: some detail is lost, but you still recognise the picture. Squashing data is the same spirit. Similar customers should still sit near each other on the small map, just as they were similar in the big table. A map of a city works the same way. The real city has millions of details, but the map keeps the roads and landmarks, and that is enough to find your way.

=== s21n ===


Why bother squashing? Three honest reasons. First, seeing: once data becomes a map, your eyes can spot groups, odd ones out, and patterns that no table would ever show you. Second, cleaning: many columns are noise, repeated information, or near-duplicates, and squashing throws away much of that clutter while keeping the main story. Third, speed: later methods work faster and sometimes better on a smaller, cleaner version of the data. The famous squashing methods have names and mathematics, and they belong to a later phase of this course. Today, remember only the intuition: many columns in, a map you can see out, with similar things still sitting close together. If the map lies about closeness, the squashing has failed. There is a price, and you should respect it. Squashing always loses something, so a responsible practitioner checks what was lost before trusting the pretty map on the screen.

=== s21o ===


Now the honest limits, because unsupervised learning has a real weakness. There is no answer key, which means there is also no score. With supervised learning, we can count how often the machine is right. With clustering, who says three groups is correct and four is wrong? Nobody. Worse, the machine will always find groups, even in pure noise. Feed it random dots with no pattern at all, and it will still draw piles and present them confidently. Some groups it finds will be meaningless accidents. So unsupervised results must be questioned: does this group make sense? Does it stay stable? Does it help a real decision? Discovery is powerful, but an unexamined discovery can be a mirage. This is why experienced practitioners test groups on fresh data. A real group reappears when new customers arrive. A mirage dissolves, and that difference is worth checking every single time.

=== s21p ===


One more limit, and it surprises everyone: the machine finds groups, but it cannot name them. It can tell you that these customers form a pile. It cannot tell you they are bargain hunters. That name came from a human who looked at the pile, saw frequent visits and low spending, and understood the story. Change the columns you feed in, and the groups change too. Feed in shoe size and favourite colour, and you will get piles that mean nothing for a shop. The machine does not know which columns matter; you do. So unsupervised learning is a partnership: the machine finds the structure, and the human judges whether the structure is real, meaningful, and worth acting on. Never skip the human part. Naming is not decoration, either. A good name like bargain hunters suggests an action, while a lazy name like group two suggests nothing. Names turn mathematics into decisions people can discuss.

=== s21q ===


Let us close Part A with the balance sheet. The good side: unsupervised learning works when labels do not exist, and labels are expensive, slow, or sometimes impossible to get. It discovers audiences, habits, and patterns nobody thought to ask about. The weak side: no score to trust, groups can be meaningless, the number of groups is a judgement call, and naming and using the groups is human work. One line to carry forward: unsupervised learning finds structure without an answer key. Pause and think once more: a music app groups songs by how they sound, with no genre labels at all. Is that supervised or unsupervised, and why? Unsupervised, of course: no labels, just similarity. Hold on to the basket picture as we move on. Sorting without instructions is one way to learn. Next comes learning without instructions too, but with a scorekeeper watching every move. You are ready for a completely different way to learn.

=== s22a ===


Part B. A completely different way to learn, and you have seen it since childhood. How do you teach a dog to sit? You do not hand the dog a textbook. You do not show it a thousand labelled photos of sitting. You wait, and when the dog sits, you give a treat and praise. When it jumps on the sofa, no treat, maybe a firm no. Slowly, the dog connects its actions with consequences, and its behaviour changes. Good actions become more likely. Bad actions fade away. That is the soul of reinforcement learning. The learner is not told the right answer. It tries things, receives rewards or penalties, and adjusts. If Part A was sorting a basket, Part B is training through consequences. Notice the timing, because it matters. The treat arrives right after the action, so the connection is easy to learn. Delay the treat by an hour, and even a clever dog learns almost nothing.

=== s22b ===


You have also lived this as a player. Think of any video game you learned by playing. Nobody explained every rule. You moved, you fell into a pit, you lost points, and you remembered. You found a shortcut, gained points, and you remembered that too. After many attempts, you played well, and you could not always explain how you knew. Reinforcement learning is that process, given to a machine. The machine plays, in a game or in the real world, and a score tells it how it is doing. Its only goal is to collect as much total reward as possible over time. Notice: no labels, no groups. Just actions, consequences, and a score that slowly teaches behaviour. Let us build this carefully on a tiny game. Your score in a game is a beautifully honest teacher. It does not flatter you, it does not explain itself, and yet round after round, it quietly reshapes how you play.

=== s22c ===


Here is our tiny game, small enough to hold in your head. A grid of sixteen squares, four by four. Our player starts at the bottom left corner. The goal, marked with a star, sits at the top right. Somewhere in the middle there is a pit: fall in, and it hurts. Every move costs one point, because wandering should not be free. Reaching the goal earns ten points. Falling in the pit loses ten points. That is the entire game. No complicated rules, no hidden mathematics. Watch the player on screen. Our job today is not to solve this game with clever formulas. Our job is to watch how a learner that knows nothing slowly becomes a player that knows the way, using nothing but rewards and penalties. Small games like this are how researchers think. If an idea cannot be explained on a sixteen square grid, it probably is not understood well enough to trust in the real world.

=== s22d ===


Now we name the pieces, one at a time, because reinforcement learning has its own small vocabulary. First: the agent. The agent is the learner, the one who acts and improves. In our game, the agent is the little player on the grid. In the dog story, the agent is the dog. In a robot, the agent is the robot's brain. Second: the environment. The environment is everything the agent lives inside and interacts with: the grid, the pit, the goal, the rules of the game. For the dog, the environment is you, the room, and the treats. The agent acts on the environment, and the environment answers back. That conversation, action and answer, action and answer, is the whole of reinforcement learning. The boundary between agent and environment is a design choice. Everything the agent controls is the agent. Everything that answers back, including the scorekeeper, belongs to the environment around it.

=== s22e ===


Third piece: the state. The state is the situation the agent finds itself in right now, described in whatever way matters for deciding. In our grid game, the state is simply which square the player is standing on. Standing next to the pit is a dangerous state. Standing next to the goal is a promising state. For the dog, the state might be: owner holding a treat, looking at me, waiting. For a chess player, the state is the position of all the pieces. The state is the agent's answer to the question: where am I, and what is happening around me? Without knowing the state, the agent cannot choose wisely, because the best move depends entirely on the situation. A good state description includes everything needed for the decision and nothing useless. Too little information, and the agent is blind. Too much, and it drowns in irrelevant detail.

=== s22f ===


Fourth piece: the action. An action is one choice the agent can make in a state. In our grid, the actions are beautifully simple: move up, move down, move left, or move right. Four possible actions in almost every square. For the dog, actions are sit, jump, bark, or run away. For a robot arm, actions might be move a little left, open the gripper, or close it. Notice how the state and the action fit together. The state says where you are. The action says what you try next. And here is the important part: at the beginning, the agent has no idea which action is good in which state. It must discover that by trying, which is exactly what the reward will teach it. Actions can be simple choices, like our four directions, or smooth movements, like turning a steering wheel a little. The idea is identical: choose, act, and face the consequence.

=== s22g ===


Fifth piece, the teacher of this whole story: the reward. After each action, the environment gives the agent a number. A positive number means: that was good, do more of that. A negative number, a penalty, means: that was bad, avoid it. In our game the numbers are simple. Every step costs one point, so the score ticks down as you wander. Reaching the goal gives ten points. Falling in the pit takes away ten points. The agent's goal is to finish with the highest total score it can. Notice what the reward does not do: it never says what the correct move was. It only grades the consequence. The agent must work out the rest by itself, through experience. Designing these numbers is real engineering work. Make the step cost too high and the agent becomes lazy. Make the pit penalty too small and it stops fearing the pit.

=== s22h ===


Time to watch learning happen, round by round, counting the score by hand. Round one: the agent knows nothing, so it moves almost randomly. Left, up, right, down, wandering around the grid like a lost tourist. Watch the score: every step costs one point, so it keeps sinking. After fourteen wandering steps, it blunders into the pit. Minus ten more. The round ends there, in failure. Total score: minus fourteen for the steps, minus ten for the pit, equals minus twenty-four. A terrible round. But it is not wasted. The agent has learned something real: that square, the pit, is dangerous, and wandering is expensive. Experience, even painful experience, is the textbook of reinforcement learning. Every beginner at any game has lived round one. The wandering, the sudden disaster, the terrible score: that is not failure of character, it is the tuition every learner pays.

=== s22i ===


Round two. The agent remembers the pit and gives it a wide berth. It still does not know the best path, so it takes a long, safe route around the edges of the grid. Eleven steps this time, no pit, and finally it reaches the star. Let us count: minus eleven for the steps, plus ten for the goal, equals minus one. Still slightly negative, but compare it with round one: minus twenty-four has become minus one. That is learning, visible in one number. The agent's behaviour changed because the rewards taught it: avoid the pit, head for the goal, and do not wander forever. Nobody programmed the route. Nobody showed the answer. The score alone shaped the behaviour. Notice the agent did not become perfect. It became less bad, in a measurable way. Reinforcement learning usually improves in these small, honest steps rather than one magical leap.

=== s22j ===


Round three, and more rounds after it. The agent keeps trying small variations. A shorter route here, one less wasted step there. Each round, the score tells it whether the variation helped or hurt. Slowly the path straightens into the best route: six steps, straight to the goal, no detours, no pit. Count it: minus six for the steps, plus ten for the goal, equals plus four. From minus twenty-four, to minus one, to plus four. Watch the bars on screen grow. That rising score is the signature of reinforcement learning. The agent was never told the path. It discovered the path by acting, suffering penalties, collecting rewards, and remembering what worked. Trial, consequence, adjustment, repeated many times. If we ran a hundred more rounds, the score would settle near the best possible, with occasional experiments. That settling, from chaos to habit, is the learning curve made visible.

=== s22k ===


What exactly has the agent learned, after all these rounds? It has learned a habit, and the technical word for that habit is a policy. A policy is simply the agent's rule of behaviour: in this state, take this action. Standing here, go up. Standing there, go right. Near the pit, never step left. Think of your own habits in a game you have mastered: you do not calculate, you just know what to do in each situation. That knowing is a policy. Reinforcement learning, in one sentence, is the search for a good policy through rewards and penalties. And notice, the policy is learned for states the agent has actually visited. New situations still require judgement, and sometimes fresh exploration. You already own policies everywhere. Your route to college, your morning routine, your exam strategy: each is a learned rule connecting situations to actions, refined by consequences over time.

=== s22l ===


That word, exploration, leads to the most famous tension in reinforcement learning. Imagine your favourite restaurant. You know the food is good. Going there is safe and satisfying: that is exploiting what you already know. But there is a new restaurant across the street. It might be worse. It might be the best food in the city. Trying it is exploring. If you always exploit, you never discover anything better. If you always explore, you eat a lot of bad meals and never enjoy the best one. Every reinforcement learning agent faces this exact trade-off, called explore versus exploit. Good agents explore a lot early, when they know little, and exploit more later, when their knowledge is worth trusting. Life is full of this tension. The known job versus the risky startup, the familiar syllabus versus the new skill: every serious decision balances exploiting the known against exploring the unknown.

=== s22m ===


Watch the trade-off inside our grid game. The agent knows a safe path that scores plus four. Exploit, and it collects plus four every round, forever, safely. But maybe there is a shortcut it has never tried, a path of five steps, or a bonus square hiding in a corner. It will never find out by playing safe. So sometimes the agent deliberately tries an uncertain move, accepting a possibly worse score today in exchange for information. That information might pay for itself many times over. Pause and think: a student who only revises chapters they already know is exploiting. A student who attempts a hard new chapter is exploring. Which student grows faster over a whole year? The wise one mixes both, and so does a wise agent. The balance also changes with time. Early in learning, exploration is cheap and information is precious. Late in learning, the same experiment costs more and teaches less, so exploitation should grow.

=== s22n ===


Now the deepest difficulty in reinforcement learning: delayed reward. In our tiny game, feedback was quick. In chess, you might make a brilliant move now, and the win arrives thirty moves later. Which of those thirty moves deserved the credit? The quiet move that set the trap? The final checkmate? This problem even has a name: credit assignment, which means working out which earlier actions deserve praise or blame for a later result. Think of studying: you study in October, and the reward, a good result, arrives in December. Connecting the two takes patience and memory. Reinforcement learning agents face the same puzzle, and much of the cleverness in this field is about giving credit fairly across long stretches of actions. Parents and teachers know this problem intimately. Praise given too late teaches little, which is why good feedback, for humans and machines alike, arrives close to the action it judges.

=== s22o ===


Where does this actually work in the real world? Game playing is the famous success: agents that played millions of games against themselves and reached superhuman skill, learning purely from win and loss rewards. Robot arms learn to grasp objects by trying, dropping, adjusting, and trying again, with a reward for a successful grip. Recommendation systems sometimes use a light form of it: show a video, watch whether you stay or skip, and treat your attention as a small reward. Notice the common thread. In each case, nobody could write down the perfect behaviour in advance, and labelled examples were not enough. But a score could be defined, and the agent could practise. Where practice is cheap and scoring is clear, reinforcement learning shines. The pattern to notice is practice. Where an agent can practise safely and cheaply, millions of times, reinforcement learning becomes powerful. Where every mistake is expensive, we must be far more careful.

=== s22p ===


Clear up the most common confusion now: a reward is not a label. In supervised learning, the label tells the machine the correct answer: this photo is a cat, this student was placed. The machine compares its guess with the truth. In reinforcement learning, nobody reveals the correct move. The reward only says how the consequence turned out: good, bad, or somewhere in between. The agent must figure out for itself which action caused it, and what to do next time. It is the difference between a teacher who shows you the answer key and a coach who only tells you the score. Both teach, but they teach very differently. If you remember one distinction from Part B, remember that one. A coach who only shows the score still teaches, but the student must do the detective work. That detective work, connecting actions to outcomes, is exactly what the agent is learning to do.

=== s22q ===


The balance sheet for reinforcement learning. The good side: it learns behaviour, not just predictions, in situations where the right action is unknown but success can be scored. It improves with experience and can discover strategies humans never thought of. The weak side: it can need enormous amounts of practice, millions of rounds, which is fine in a game and dangerous with a real robot or a real car. And designing the reward is delicate: reward the wrong thing, and the agent will cleverly do the wrong thing, very well. One line to carry forward: reinforcement learning improves behaviour through rewards and penalties. Pause and think: a dog, a game player, and a robot arm walk into this lecture. Keep the little grid game in mind as we finish. Sixteen squares, one pit, one star, and a score: that tiny world contains the entire logic of reinforcement learning. What do all three share? Actions, consequences, and learning from the score.

=== s23a ===


Part C: all three types side by side, so the map in your head becomes one clean picture. Supervised learning, from Day 3, in one line: learn from labelled examples to predict the answer. Unsupervised learning: no labels, find the hidden structure, the groups, the pairs, the map. Reinforcement learning: no labels either, but learn behaviour from rewards and penalties over time. Look at the table on screen. What goes in? Labelled examples, unlabelled data, or actions in an environment. What comes out? A prediction, a discovered structure, or a policy, a habit of behaving well. And where does the feedback come from? The answer key, the data itself, or the score. Three types, three different sources of learning. That table is worth copying into your notebook. If the table feels simple, that is because the ideas are simple. Most confusion in machine learning comes from mixing these three up, not from any deep mathematics hiding underneath.

=== s23b ===


Now classify with me, live. Scenario one: a bank has ten years of loan records, each marked repaid or defaulted, and wants to predict risk for new applicants. Labels exist, prediction is the goal: supervised. Scenario two: a shopping mall has records of thousands of visitors but no categories, and wants to discover natural types of shoppers. No labels, structure is the goal: unsupervised clustering. Scenario three: a delivery robot learns routes in a warehouse, rewarded for fast deliveries and penalised for collisions. Actions, consequences, a score: reinforcement learning. Notice the deciding questions were never about the industry. They were about the data and the feedback. Labels and prediction, structure without labels, or behaviour shaped by rewards. Answer those, and the type chooses itself. Try reversing each scenario in your head. Give the mall labelled shopper types, and clustering becomes classification. The data you have, not the building you are in, decides the type.

=== s23c ===


Three more, a little trickier. Scenario four: a music app groups millions of songs by sound, so listeners can discover similar songs, with no genre labels used at all. Unsupervised: similarity groups, discovered. Scenario five: an email system learns from messages users marked as spam or not spam. Those marks are labels, so this is supervised, even though it feels automatic. Scenario six: a game character that gets points for collecting coins and loses points for falling, improving over thousands of games. Reinforcement learning, clearly. Here is your decision flow, three questions in order. Do labelled examples exist and must I predict? Supervised. Is there no label, but hidden structure to discover? Unsupervised. Must an agent learn behaviour from a score over time? Reinforcement. Keep that order, and scenarios stop being scary. These six scenarios cover a surprising amount of industry. Banks, hospitals, shops, robots, and games all reduce, in the end, to labels, structure, or scores. Learn to see that reduction.

=== s23d ===


Three confusions to bury before the quiz. Confusion one: unsupervised means the machine learns nothing, because nobody teaches it. Wrong. It learns structure; the teaching signal comes from the data itself, from similarity and patterns. Confusion two: clustering is just classification with extra steps. Wrong. Classification uses labels and predicts a known category. Clustering invents the categories from unlabelled data. Confusion three: reinforcement learning is supervised learning because rewards are labels. Wrong, as we saw: a label reveals the correct answer, a reward only grades the consequence. If you can explain these three distinctions to a friend without notes, you understand today. And explaining to a friend, honestly, is the best test of learning there is. Say these distinctions out loud once, in your own words. Teaching an idea, even to an empty room, exposes the gaps that silent reading politely hides from you.

=== s23e ===


Quiz time. Three questions, think before the answers arrive in a moment. Question one. A hospital has records of fifty thousand patients: age, symptoms, test results, but no diagnosis column is given to the machine. The hospital asks the machine to find natural groups of similar patients, to plan wards and staff. Which type of learning is this: supervised, unsupervised, or reinforcement? And which idea from today is being used? Do not rush. Ask yourself the deciding questions. Are there labels? Is the goal prediction, discovery, or behaviour? Picture the dots, and picture what the machine is being asked to do with them. Hold your answer, with your reason, because the reason matters more than the word. One hint before you decide. The hospital is not asking who will recover and who will not. It is asking which patients resemble each other. That wording is the clue.

=== s23f ===


Question two. A small robot vacuum cleaner is learning to clean a room. It earns points for every patch of floor it cleans, loses points when it bumps into furniture, and loses more when its battery dies far from the charger. Over hundreds of runs, it cleans faster and bumps less. Which type of learning is this? And name the agent, the environment, and the reward in this story. Also think: is the robot exploring, exploiting, or both, when it tries a corner it has never visited? Take your time. The vocabulary from Part B was built exactly for stories like this one, so use it. Agent, environment, state, action, reward, policy: see how many you can point to. Another hint: nobody is showing the robot the correct route. The room itself, through points and penalties, is doing all the teaching. Ask yourself what we called that arrangement.

=== s23g ===


Question three, the subtle one. An online shop notices that customers who buy running shoes often buy sports socks in the same order, and it starts suggesting socks at checkout. Nobody labelled these pairs; the pattern was counted from thousands of past orders. Which type of learning found this pattern, and which idea from Part A is it? Then the twist: the same shop also predicts, from labelled past data, whether a customer will return an item. Which type is that second system? Two systems, one shop, possibly two different types. Decide each one separately, using the deciding questions: labels or no labels, prediction, discovery, or behaviour? When you are ready, the answers are next. And notice the shop is not choosing between the two systems. Real products happily run several types of learning side by side, each answering a different question about the same customers.

=== s23h ===


Answers. Question one: unsupervised learning, specifically clustering. No diagnosis labels were given, and the goal was discovering groups of similar patients, exactly like our customer dots. Question two: reinforcement learning. The agent is the vacuum robot, the environment is the room with its furniture and charger, and the reward is points for cleaned floor minus penalties for bumps and a dead battery. Trying a new corner is exploring; repeating its best route is exploiting. Question three: the shoe and sock pattern is unsupervised association, things appearing together, counted from orders. The returns prediction uses labelled past data to predict an answer, so that one is supervised. If you reasoned your way to those answers, even slowly, today has done its job. If one answer surprised you, revisit that part of the lecture with fresh eyes. Surprise is a precise pointer to the exact idea that still needs one more pass.

=== s23i ===


Let us gather the whole day into one summary you can revise from. Unsupervised learning discovers structure without labels: clustering finds natural groups by similarity, association finds things that appear together, and squashing many columns into a map lets us see patterns. Its weakness: no score, possibly meaningless groups, and humans must name and judge them. Reinforcement learning improves behaviour through rewards and penalties: an agent acts in an environment, in a state, choosing actions, collecting rewards, and slowly learning a policy. Its tensions: exploring versus exploiting, and delayed rewards that make credit hard to assign. And supervised learning stands beside them: labelled examples in, predictions out. Three types, three sources of feedback. That is the complete map of how machines learn, at the level you need today. Copy that summary into your notebook in your own handwriting. The physical act of writing it, slowly, will do more for your memory than screenshotting this slide ever could.

=== s23j ===


Thirty-second recap. Unsupervised: no labels, find the groups and patterns hiding in the data. Clustering groups by similarity; association finds things bought together. Reinforcement: an agent acts, earns rewards or penalties, and learns a better policy over time. Explore sometimes, exploit what works, and remember, a reward is not a label. No answer key in either type, yet both truly learn.

=== s23k ===


Your assignment today takes twenty to twenty-five minutes, needs no code, and lives in the assignment file with this video. You will group a small set of customers by eye and defend your groups. You will count a tiny set of shopping bills and find which items are associated. You will walk our grid game for a few rounds, counting scores by hand, and decide when the agent should explore. And you will classify six real scenarios into the three types, with reasons. Do it on paper, honestly, before checking the solutions. These judgement calls are the real skill; the algorithms in later phases are machinery that serves them. Twenty honest minutes on paper will fix today's ideas far better than rewatching this lecture. And if a question feels ambiguous, write down why. Noticing that a scenario could be framed two ways is not weakness; it is exactly the judgement this course is building.

=== s23l ===


That closes Day 4. You came in knowing how machines learn from an answer key. You leave knowing how they learn without one: by discovering structure hiding in data, and by improving behaviour through rewards and penalties. Keep the deciding questions in your pocket: labels or no labels, prediction, discovery, or behaviour? Tomorrow, Day 5, we ask two completely different questions: when does a model learn, and what does it remember? Batch versus online learning, and instance-based versus model-based learning. Bring your notebook, bring your questions, and I will see you on Day 5. You are building the map before the machinery, and that order, judgement first and algorithms second, is exactly how strong practitioners are made. One last thought before you go. You now know all three ways machines learn. Everything after today is detail, machinery, and practice built on this simple, complete map.

