``` async promptForMenu(step) {     
        var suggestedActions = MessageFactory.suggestedActions(['FAQs', 'Product Search', ,'Explore Products'], 'How can I help? ');
        return step.prompt(MENU_PROMPT,suggestedActions);
    }
    async handleMenuResult(step) {
        switch (step.result) {
            case "FAQs":
                return step.beginDialog(FAQ_DIALOG);
            case "Product Search":
                return step.beginDialog(PRODUCT_SEARCH_DIALOG);
            case "Explore Products":
                return step.beginDialog(NAVIGATE_DIALOG);
            default:
                const results = await luis.recognize(step.context);
                const topIntent = results.luisResult.topScoringIntent;
                if(topIntent.intent == 'ProductSearch'){
                    let name =  results.entities && results.entities.name ? results.entities.name[0] : 'Any';
                    return step.beginDialog(PRODUCT_SEARCH_DIALOG, {name});
                }
                else if (topIntent.intent == 'ExploreProduct'){
                    let style =  results.entities && results.entities.style ? results.entities.style[0] : 'Any';
                    let category =   results.entities && results.entities.category ? results.entities.category[0] : `All`;
                    let size =   results.entities && results.entities.size ? results.entities.size[0] : `All`;

                    if(style == 'Any' && category == 'Any'  && size == 'Any'){
                        style = null;
                        category = null;
                        size = null;
                    }
                    return step.beginDialog(NAVIGATE_DIALOG, {style: style, category: category,size:size});
                }       
                else if (topIntent.intent == 'FAQ'){
                    return step.beginDialog(FAQ_DIALOG);
                }       
                else if (topIntent.intent == 'History'){
                    return step.beginDialog(HISTORY_DIALOG);
                }                   
        }
        return step.next();
    }```