This is meant to help you quickly get started in building reform forms for prospero. It's highly recommended you also review the documentation on the [reform page](https://github.com/apotonick/reform) as well.

Reform is a gem that helps you create form objects which you can use to validate model updates, without tightly coupling your validation logic to your model. Here's a simple sample form 

    module CreateEvent
      class Create < Prospero::Form
        property :title
        property :start_date

        validates :title, presence: true
        validate :start_date_cannot_be_in_the_past

        def start_date_cannot_be_in_the_past
          errors.add(:start_date, "can't be in the past") if
            !start_date.blank? and expiration_date < Date.today
        end
      end
    end

Form's inherit from Prospero::Form and are built up using a simple dsl. You declare your form's properties with the `property` method, and then provide validations much like you would with an activerecord model. on a call to `validate(params)` Reform will run these validations and populate the `errors` collection with any errors. Then a subsequent call to `save` will sync the params from the form to the form model so the model can be saved with the new data.

Note for those familar with Reform, Prospero::Form is a very thin wrapper around the Reform::Form class. Basically the only functionality it adds, is the `safe_params` method, which will filter out any params passed into `form.validate(params)` which do not have a corresponding property on the form.