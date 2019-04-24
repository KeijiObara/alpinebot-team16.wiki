```
const { ComponentDialog, ConfirmPrompt, ChoicePrompt, TextPrompt, WaterfallDialog } = require('botbuilder-dialogs');
const { CardService } = require('../shared/cardService');
const { QueryFilter } = require('azure-search-client');

class navigateDialog extends ComponentDialog {
    constructor(dialogId,azureSearch,searchIndex,userInfoAccessor) {
        super(dialogId);

        //new instance of card service for rednering carousels and cards
        const cardService = new CardService();

        // ID of the child dialog that should be started anytime the component is started.
        this.initialDialogId = dialogId;

        // Define the prompts used in this conversation flow.
        this.addDialog(new ChoicePrompt('choicePrompt'));

        // Define the conversation flow using a waterfall model.
        this.addDialog(new WaterfallDialog(dialogId, [
            async function(step){
                if(step.options && step.options.genre){
                    step.values.fromNlp = true;
                }
                return step.next();
            },
            async function (step) {
                if(step.options && step.options.day){
                    return step.next();
                }

                return await step.prompt('choicePrompt', {
                    choices: ["Friday", "Saturday", "Sunday", "Any"],
                    prompt: "Which days would you like to hear music? ",
                    retryPrompt: "That is not a valid response. Please select one of the options"
                });
            },
            async function (step) {
                
                if(step.options && step.options.genre){
                    return step.next();
                }
                step.values.day = step.result.value;
                
                var promptText = "What genre of music would you like to see on " + step.values.day + "?";
                return await step.prompt('choicePrompt', {
                    choices: ["Rock", "Jazz", "Country", "Electronic", "Hip-Hop", "Alternative", "Blues",'Any' ],
                    prompt: promptText,
                    retryPrompt: "That is not a valid response. Please select one of the options"
                });
            },
            async function (step) {
                const state = step.values;
                let genre=null;
                let day=null;
                if(step.options && step.options.genre && step.options.genre){
                    genre = step.options.genre;
                }
                else{
                    genre = step.result.value;
                }

                if( step.options && step.options.day && step.options.day){
                    day = step.options.day;
                }
                else{
                    day = state.day;
                }

                let filter = new QueryFilter().eq('genre', genre);
                if(genre == 'Any'){
                    filter = new QueryFilter().eq('day', day);
                }
                if (day != 'Any' && genre != 'Any'){
                  filter = QueryFilter.and(
                    new QueryFilter().eq('genre', genre)
                                     .eq('day', day)
                    )
                }
                const resp = await azureSearch.indexes.use(searchIndex).buildQuery()
                .filter(filter)
                .executeQuery();
                const results = resp.result.value;     
                if (results.length > 0) {
                  let message = results.length > 1 ? `Here are all the ${genre} shows on ${day}!` : `Here is the  ${genre} show on ${day} !`;
                  await step.context.sendActivity(message);
                  let cards = cardService.renderCarousel(results) 
                  await step.context.sendActivity(cards);
                  if(!step.values.fromNlp){
                    await step.context.sendActivity(`Btw you could have asked me 'what ${genre != 'Any' ? genre: ''} bands are playing${day != 'Any' ? ' on ' + day : ''}?'. `);
                  }
                  return step.endDialog();
                } else {
                  return await step.context.sendActivity('Sorry - no bands were found.');
                }
            }
        ]));
    }
}

exports.NavigateDialog = navigateDialog;
```