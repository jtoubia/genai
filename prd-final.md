# CuisineIQ — Final Product Requirements Document

**Joshua Toubia | ESTEEM Generative AI + Algorithmic Systems | December 3, 2026**

**Submitted product:** [CuisineIQ checkpoint prototype](https://international-cooking-assistant.replit.app/)

## 1. Problem and primary user

People interested in cooking international dishes can find recipes online, but moving from a recipe to an actual meal is often difficult. Unfamiliar ingredient names, specialty products, uncertainty about substitutions, and difficulty knowing where to shop create additional work. A user may switch among recipe websites, search engines, grocery websites, and maps before knowing what to buy. Dietary restrictions add another layer of complexity.

CuisineIQ primarily serves young adults and relatively inexperienced home cooks who want to recreate dishes from other cultures. This includes students who discover dishes through restaurants, friends, or social media, as well as people who miss foods they grew up eating. Their goal is to understand what a dish requires and leave with a practical cooking and shopping plan. CuisineIQ is designed to reduce the friction between deciding what to cook and preparing to cook it. It is not intended to replace professional dietary advice or guarantee that a store carries an ingredient.

## 2. Central user journey

The submitted prototype supports one end-to-end task: turn a dish into a personalized recipe and shopping list.

1. The user enters a dish name in a free-text field, the number of servings, dietary preferences, desired heat level, and ZIP code.
2. CuisineIQ generates a recipe with ingredient quantities and cooking instructions tailored to those inputs.
3. The user reviews the recipe and any proposed ingredient substitutions. A dietary conflict that cannot be resolved automatically requires the user to make a choice before the substitution is applied.
4. The user checks off ingredients they already have at home.
5. CuisineIQ produces a shopping list of the remaining ingredients, organized under the selected grocery store from the prototype's placeholder store options.
6. The user can return to the inputs to request a different dish or revise the plan.

For example, a user can request Ethiopian Doro Wat for three people, dairy-free and mild. The resulting plan includes a recipe, a dietary substitution decision where relevant, and a shopping list after the user identifies ingredients already on hand.

## 3. Features and implementation status

| Feature | Status | Scope of the submitted prototype |
| --- | --- | --- |
| Dish entry, servings, dietary and heat preferences, ZIP code | Functional, live AI | Free-text dish entry and preference controls; ZIP codes can be entered and changed, dish entered not from list of popular dishes is sourced with AI. |
| Personalized recipe generation | Functional; live AI | Produces ingredients, quantities, and instructions for the requested dish and preferences. Broad accuracy across all dishes is not established. |
| Dietary substitutions and user review | Functional with manual decisions | The system presents substitutions and requires a user decision in certain unresolved dietary conflicts. This is not comprehensive allergen verification. |
| Pantry selection and remaining shopping list | Functional | Users mark ingredients they already have; the shopping list reflects the remaining items. |
| Grocery-store selection | Simulated/placeholder data | The interface demonstrates how a store-associated shopping list could work; actual local availability, inventory, and pricing are not verified. |
| Input validation and plan updates | Partial | Blank input produces a warning; checkpoint testing identified a stale-plan behavior when an update was attempted with a blank dish. |
| Live inventory, price comparison, store optimization, and broader restaurant discovery | Planned, not implemented | Possible future extensions; none are required for the submitted flow. |

## 4. Role of AI

AI is used at the recipe-generation stage to interpret the user's open-ended dish request and adapt the recipe to serving size, dietary preferences, and desired heat. It returns a structured cooking plan consisting of ingredients, quantities, instructions, and relevant substitutions. The ZIP code supports the location-oriented experience, but it does not establish that real local inventory was retrieved.

A conventional recipe database or search engine could return an existing recipe, and a rules-based system could scale known ingredient quantities. However, free-text dish requests span many cuisines, spelling variations, and combinations of dietary and taste preferences. Generative AI offers a flexible way to combine those inputs into one coherent draft plan without requiring a separately written template for every possible combination. The intended value is personalization and reduced searching, not AI for its own sake.

Deterministic operations, such as selecting pantry items and filtering the shopping list, are better handled by ordinary application logic. Store availability is a factual question that should ultimately be handled using verified external data, not a model's guesses. The user remains in control by reviewing the generated recipe, selecting ingredients already owned, making unresolved substitution decisions, and choosing whether to follow the plan.

## 5. Implementation overview

CuisineIQ is a browser-based prototype developed and deployed through Replit using AI-assisted development. Its user interface collects the dish and preference inputs, presents the generated recipe, and supports ingredient selection and shopping-list creation. The submitted checkpoint uses live AI recipe generation, as exercised in the repeat-request tests. The exact model/provider was not independently verified in the checkpoint documentation; this document therefore does not claim a particular model name or version.

```text
Dish + serving size + dietary preference + heat + ZIP code
                         |
                  Recipe generation
                         |
             Ingredients + cooking steps
                         |
       Substitution review / manual choice if needed
                         |
             Select ingredients already owned
                         |
           Remaining ingredients / shopping list
                         |
             Placeholder grocery-store selection
```

The grocery-store information is illustrative rather than a live retailer integration. The final submission retains the checkpoint version; no new model, inventory service, or backend capability is claimed.

## 6. Evidence and product decisions

The [checkpoint evaluation](evaluation.md) and [revision documentation](revision.md) contain the original test results, peer-feedback response, risk response, and before-and-after comparison. Three findings were especially important:

**Personalization and repeatability.** Peer feedback indicated that the initial experience underused AI and suggested more personalized adaptation and shopping assistance. The revised prototype supports open-ended dish entry and personalized recipe generation rather than relying solely on a narrow set of prepared dishes. Three repeated requests for Ethiopian Doro Wat for three people, dairy-free and mild produced identical reported results, with no observed difference affecting usability or dietary safety in those runs. This supports repeatability for one tested request, not general accuracy or consistency across every cuisine.

**Dietary conflicts require user control.** In checkpoint Test 3, the dairy-free Doro Wat request required a manual choice involving niter kibbeh, a spiced clarified butter. The test demonstrated that the user could resolve the conflict rather than silently receiving an incompatible substitution. However, Test 5 did not present a dairy-containing replacement, so restoration behavior in that specific scenario was not established. These observations support the presence of a decision mechanism, not a guarantee of dietary or allergy safety.

**Validation and realistic scope.** Test 4 partially passed: blank dish input triggered a validation warning, but attempting to update the plan retained the previous Doro Wat plan. A future improvement should make the relationship between invalid input and existing results clearer. Peer feedback also suggested optimizing store recommendations; the checkpoint demonstrates the shopping-list experience using placeholder store data instead of claiming unverified inventory. No evidence establishes that the recommended store actually stocks a particular ingredient or minimizes travel or cost.

## 7. Limitations and next priorities

CuisineIQ is a planning assistant for home cooking. Generated recipes may omit essential ingredients, misstate quantities or instructions, mishandle regional variations, or suggest substitutions that change a dish substantially. The prototype has limited dietary testing and does not establish allergen-free preparation, ingredient-label accuracy, cross-contact prevention, or food-safety validation. Its store options demonstrate the intended workflow rather than verified purchasing information. Testing was limited to the checkpoint cases and cannot establish market demand or broad recipe reliability.

If development continued, the highest-value next step would be to validate the local sourcing experience with a limited set of actual grocery stores and specialty ingredients. I would compare recommendations against confirmed availability and observe whether target users can complete a real shopping task. This would test the original value proposition beyond recipe generation. Dietary conflict handling and the stale-plan validation issue would also need attention before broader release. The priority is reliable, useful information rather than adding more AI features.
