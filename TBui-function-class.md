TBui contains all UI elements (who would have guessed) starting with all the images we insert on reddit encoded in base



##### TBui.standardColors

Colors as used by usernotes. 

### HTML generation

##### TBui.popup

Generates the html for a toolbox popup window. 

Usage example: 

$popup = TB.ui.popup(
            'Mod Actions  - /u/' + user,
            [
                {
                    title: 'Role',
                    id: 'user-role', // reddit has things with class .role, so it's easier to do this than target CSS
                    tooltip: 'Add or remove user from subreddit ban, contributor, and moderator lists.',
                    content: (subreddit
                        ? '\
                    <div class="current-sub">\
                        <input type="checkbox" class="action-sub" name="action-sub" value="' + subreddit + '" id="action-' + subreddit + '" checked>\
                        <label for="action-' + subreddit + '">&nbsp;&nbsp;/r/' + subreddit + ' (current)</label>\
                    </div>'
                        : ''
                    ) + '\
                    <div class="saved-subs">\
                    </div>\
                    <div class="other-subs">\
                        <input type="checkbox" class="action-sub ' + modbutton.OTHER + '-checkbox name="action-sub" value="' + modbutton.OTHER + '">\
                        <select class="' + modbutton.OTHER + '" for="action-' + modbutton.OTHER + '"><option value="' + modbutton.OTHER + '">(select subreddit)</option></select>\
                    </div>\
                    <div class="ban-note-container"><input id="ban-note" class="ban-note" type="text" placeholder="(ban note)" maxlength="300"></input><br>\
                    <textarea name="ban-message" class="ban-message" placeholder="(ban message to user)" ></textarea><br>\
                    <input type="number" min="1" max="999" name="ban-duration"  class="ban-duration" placeholder="time (days)"> <label class="ban-span-include-time"><input type="checkbox" name="ban-include-time" class="ban-include-time" value="ban-include-time"> Include in message </label>\
                    </div>',
                    footer: '\
                    <span class="status error left"></span>\
                    <select class="mod-action">\
                        <option class="mod-action-negative" data-action="banned" data-api="friend">ban</option> \
                        <option class="mod-action-positive" data-action="banned" data-api="unfriend">unban</option> \
                        <option class="mod-action-positive" data-action="contributor" data-api="friend">approve</option> \
                        <option class="mod-action-negative" data-action="contributor" data-api="unfriend" >unapprove</option> \
                        <option class="mod-action-positive" data-action="moderator" data-api="friend">mod</option> \
                        <option class="mod-action-negative" data-action="moderator" data-api="unfriend" >demod</option> \
                    </select>\
                    <button class="save">' + modbutton.saveButton + '</button>\
                    <button title="Global Action (perform action on all subs)" class="global-button"' + (showglobal ? '' : 'style="display:none;"') + ';">Global Action</button>'
                },
                {
                    title: 'User Flair',
                    tooltip: 'Edit User Flair.',
                    content: '\
                        <p style="clear:both;" class="mod-popup-flair-input"><label for="flair-text" class="mod-popup-flair-label">Text:</label><input id="flair-text" class="flair-text" type="text"></input></p>\
                        <p style="clear:both;" class="mod-popup-flair-input"><label for="flair-class" class="mod-popup-flair-label">Class:</label><input id="flair-class" class="flair-class" type="text"></input></p>',
                    footer: '\
                    <span class="status error left"></span>\
                    <button class="flair-save">Save Flair</button>'
                },
                {
                    title: 'Send Message',
                    tooltip: 'Send a message from the subreddit.',
                    content: '\
                        <input id="subreddit-message-subject" class="subreddit-message-subject" type="text" placeholder="(subject)" maxlength="100"></input><br>\
                        <textarea name="subreddit-message" class="subreddit-message" placeholder="(message to user)" ></textarea><br>\
                        <span id="subreddit-message-callback"></span>\
                        ',
                    footer: '\
                    <span class="status error left"></span>\
                    <button class="message-send">Send Message</button>'
                }
            ],
            '<label class="user">' + user + '</label><label class="subreddit">' + subreddit + '</label><label class="thing_id">' + thing_id + '</label>',
            'mod-popup' // class
        ).appendTo('body');

##### TBui.overlay 

Generates the html for a toolbox big overlay window. 

### Selecting stuff
 
##### TBui.selectSingular

##### TBui.selectMultiple


### Feedback methods 

##### TBui.textFeedback 

Feed this a bit of text and the type of feedback and it will show it to the user for a few seconds. 


##### TBui.longLoadSpinner

Our awesome long load spinner that ended up not being a spinner at all. It will attend the user to ongoing background operations with a warning when leaving the page.
