# Questionnaire Entity Relationship Diagram
![Questionnaire ER diagram](https://user-images.githubusercontent.com/58165815/217251318-b6ef9f48-61e6-4fc4-9030-d330fde565f0.svg)

[View in lucid.app](https://lucid.app/lucidchart/72a39d0c-f7af-478f-8918-57cf180857db/edit?invitationId=inv_14ae976e-2209-44bb-9079-26263a8e4ae9)

## Description of tables

* **template_categories** <br />
Template categories are used to categorize templates and questions. This is so that only relevant questions for the template are used in the template. For example, questions for the `Visits` template are not relevant in the `Proposals` template.

* **template_groups**<br />
`Proposal` and `Proposal ESI (Experiment safety inputs)` templates share the same template category because they utilize the same question bank, but they belong to different template groups because they have different purposes. A template group is used to further segregate the templates. 

* **active_templates**<br />
The templating system is a simple and generic question/answer system. Most use cases require to have one or more templates defined, but only one being active system-wide. The information about which is the active template for the group is stored in this table.
For the front to use active_templates functionality you can use HOC `withMarkTemplateAsActiveAction` and wrap the `DefaultTemplatesTable` or any other templates table.

* **topics**<br />
Topics are a way to group questions within the template together in multiple steps. They have a clear visual representation in the questionnaire and are visualized as steps.

* **question_dependencies**<br />
The template is a dynamic questionnaire form. It can be made so that the visibility of some questions depends on answers made for other questions before. This table describes these dependencies.

* **templates**<br />
A set of questions

* **questionaries**<br />
A set of answers

* **proposals, samples, visits, etc...**<br />
In the context of questionnaires, these tables are external entities that reference the questionnaire as a related set of questions/answers questionnaire by its `questionary_id`
