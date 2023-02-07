# Questionnaire Entity Relationship Diagram
![Questionnaire ER diagram](https://user-images.githubusercontent.com/58165815/217251318-b6ef9f48-61e6-4fc4-9030-d330fde565f0.svg)

> Edit diagram
> https://lucid.app/join
> Join ID: `69A EKK`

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

