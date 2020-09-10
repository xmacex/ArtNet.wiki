# Feb 19
Regarding some updates today I was finally able to train the two models as it had been mentioned. Although, now when loading the model while testing I get several errors, it seems that having the model in this two cases makes the load function confuse. I will be checking on this error later.

Still, here I attach the losses from the models while training, with fine tuning being training the whole network while feature extractor is just using the final layers of the model. 



I just have a question for sebastian of something I found very weird. While doing the model, I had this lines of codes:
```
for parameters in [feature.parameters() for i, feature in enumerate(features) if i <= 4]:
    for parameter in parameters:
        parameter.requires_grad = True
```
in here I am using the fine tuning, but while training the two models I found that this method which should have all the parameters used for gradient change, the training is faster. I found this odd since I would expect it to be the other way arround. Would this make sense to you Sebastian?
