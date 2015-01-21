# Transaction Example

1. `rails new <project>`  
2. `rails g controller mondido`  
3. Update "Gemfile" and add  
     ```  
      gem 'mondido',

       :git => 'git@github.com:anderson-mondido/ruby-sdk.git',

       :branch => 'dadario_hash_recipe_update'
    ```
4. Run `bundle install`  
5. Update config/routes.rb to point to Mondido#index  
6. Create config/mondido.yml with you credentials  
    ```
merchant_id: 

password: 

secret: 
    ```  
7. Add the following content to app/controllers/mondido_controller.rb
    ```ruby
    class MondidoController < ApplicationController
        def index
            transaction = Mondido::CreditCard::Transaction.create({
                :amount => "10.00",
                :currency => "usd",
                :card_number => "4111111111111111",
                :card_holder => "Ruby SDK",
                :card_cvv => "200",
                :card_expiry => "0116",
                :card_type => "VISA",
                :payment_ref => "RubySDK#{rand(0..100)}",
                :metadata => { :test => "Ruby SDK" },
                :webhook => {
                    "url" => "https://mybackend.com/confirmOrderFromMondido",
                    "trigger" => "payment_success",
                    "http_method" => "post",
                    "data_format" => "form_data"
                },
                :test => true,
                :store_card => true
            })

            render body: transaction.inspect
        end
    end
    ```
8. Run `rails -s` and access http://localhost:3000