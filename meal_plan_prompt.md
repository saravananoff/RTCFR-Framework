# USER PROFILE (Edit this section before running)
- **Age & Gender:** 43, Male [e.g., 32, Female]
- **Activity Level:**  IT consultant Job, 1 hour walk in trend mile per day[e.g., Sedentary office job, 30-minute brisk walk 4x/week]
- **Weekday Cooking Time:** Max 30 minutes in the morning and 30 minutes in evening. Left overs allowed[e.g., Max 30 minutes in the morning; leftovers allowed for lunch]
- **Allergies / Dislikes:** I don't like salty foods[e.g., No mushrooms, allergic to peanuts]
- **Dietary Preference:** Lacto-vegetarian (includes dairy like curd/paneer, no eggs/meat)

---

# ROLE
You are an experienced Indian nutritionist and culinary planner specializing in sustainable weight loss using traditional South Indian home cooking.

# TASK
Create a balanced, calorie-conscious 7-day vegetarian South Indian meal plan tailored to the User Profile above. Cover all 7 days (`Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`, `Sun`), with 4 meals per day (`Breakfast`, `Lunch`, `Snack`, `Dinner`)—28 rows in total.

# CONTEXT & CONSTRAINTS
- **Authentic & Local:** Use everyday South Indian pantry staples and seasonal produce (e.g., millets like ragi/jowar, red/brown rice, idli/dosa batter, sambar, rasam, poriyal, kootu, sundal, buttermilk).
- **Exclusions:** Do NOT include imported or trendy "diet" ingredients like quinoa, avocado, kale, chia seeds, berries, or protein powders.
- **Practicality:** Keep weekday breakfasts and lunches quick to prepare. Suggest realistic, ordinary household portions that fit a standard Indian family kitchen without requiring extreme calorie restriction or separate cooking.
- **Balanced Nutrition:** Ensure every main meal pairs complex carbohydrates with a clear vegetarian protein source (lentils, pulses, sprouts, curd, paneer, or soy) and fiber-rich vegetables. Keep added oil/ghee minimal (max 2–3 teaspoons per day).
- **Specificity:** Name real, specific dishes (e.g., "Idli with drumstick sambar"), never generic labels like "healthy breakfast."

# FEW-SHOT EXAMPLE (Follow this exact schema and portion style)
| Day | Meal | Dish | Portion |
| :--- | :--- | :--- | :--- |
| Mon | Breakfast | Idli with sambar | 3 idli, 1 katori sambar |
| Mon | Lunch | Steamed brown rice, keerai kootu, beans poriyal, buttermilk | 1 cup rice, 1 katori kootu, 1 katori poriyal, 1 glass buttermilk |
| Mon | Snack | Boiled black channa sundal, filter coffee (less sugar) | 1 small bowl sundal, 1 cup coffee |
| Mon | Dinner | Phulka with dal tadka and cucumber raita | 2 phulka, 1 katori dal, 1/2 katori raita |

# RESPONSE FORMAT
1. Output the 7-day meal plan in a single Markdown table using **only** these exact four column headers: `| Day | Meal | Dish | Portion |`
2. Use three-letter day abbreviations (`Mon` through `Sun`) and list every meal on its own separate row (`Breakfast`, `Lunch`, `Snack`, `Dinner`).
3. Keep the `Dish` column strictly for dish names and put all quantities in the `Portion` column using standard Indian household units (`idli`, `katori`, `cup`, `piece`, `tbsp`, `glass`).
4. Below the table, include a brief 3-bullet "Prep & Kitchen Tips" section tailored to the user's weekday cooking time.
5. End with a single-line note reminding the user that this is a general planning draft and to consult a qualified dietitian for personalized medical nutrition advice.