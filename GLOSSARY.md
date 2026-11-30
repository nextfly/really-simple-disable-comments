# Really Simple Disable Comments

A WordPress plugin that switches off public commenting site-wide while leaving the block editor's editorial collaboration working. Nothing is ever deleted; everything it hides comes back when the plugin is deactivated.

## Language

### Comment families

**Public comment**:
Any comment that is not an Editorial comment: visitor comments, pingbacks, trackbacks, and other plugins' comment types such as product reviews. This is what the plugin disables.
_Avoid_: regular comment, normal comment, front-end comment

**Editorial comment**:
A Note or a Reaction. Editorial comments are private collaboration between people who can edit a post, and the plugin keeps them working in the block editor.
_Avoid_: internal comment, admin comment

**Note**:
An editorial comment left on a post in the block editor (WordPress 6.9+).
_Avoid_: editorial note (in prose; kept only in the `rsdc_allow_editorial_notes` filter name), block comment

**Reaction**:
An emoji response to a Note (WordPress 7.2+). It always belongs to a Note and follows that Note's rules.
_Avoid_: note reaction, like, emoji
