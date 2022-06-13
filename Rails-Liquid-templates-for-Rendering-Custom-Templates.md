``` Ruby

module ActionView
  class Template
    module Handlers
      # Add support for Liquid templates
      class LiquidHandler
        def self.call(_template, render_str)
          "ActionView::Template::Handlers::LiquidHandler.new(self).render('#{render_str}', local_assigns)"
        end

        def initialize(view)
          @view = view
        end

        def assigns(local_assigns)
          @view.controller.headers['Content-Type'] ||= 'text/html; charset=utf-8'
          assigns = @view.assigns
          assigns['content_for_layout'] = @view.content_for(:layout) if @view.content_for?(:layout)
          assigns.merge!(local_assigns.stringify_keys)
          assigns
        end

        def controller
          @view.controller
        end

        def filters
          if controller.respond_to?(:liquid_filters, true)
            controller.send(:liquid_filters)
          elsif controller.respond_to?(:master_helper_module)
            [controller.master_helper_module]
          else
            [controller._helpers]
          end
        end

        def render(template, local_assigns = {})
          liquid = Liquid::Template.parse(template)
          liquid.render(
            assigns(local_assigns), filters:, registers: { action_view: @view, controller: @view.controller }
          )
        end

        def compilable?
          false
        end
      end
    end
  end
end

ActionView::Template.register_template_handler :liquid, ActionView::Template::Handlers::LiquidHandler
```

These links helped:
https://medium.com/@pratikbh06/customisable-email-templates-in-rails-made-easy-using-panoramic-and-liquid-rails-d1d71f61387d
http://royvandermeij.com/blog/2011/09/21/create-a-liquid-handler-for-rails-3-dot-1/

```ruby
      format.html do
        render locals: { name: 'John Doe' }
      end
```