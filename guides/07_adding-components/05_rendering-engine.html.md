---
chapter: Adding Components
title: Rendering Engine
---

# Rendering Engine


Contributing a rendering engine to Padrino is actually quite straightforward. For this guide, let's assume we want to add `haml` as a rendering engine integrated into Padrino.


First let's add rendering engine into the generator in [padrino-gen/generators/components/renderers/haml.rb](http://github.com/padrino/padrino-framework/blob/master/padrino-gen/lib/padrino-gen/generators/components/renderers/haml.rb):


```ruby
# padrino-gen/lib/padrino-gen/generators/components/renderers/haml.rb
def setup_renderer
  require_dependencies 'haml'
end
```


Let's also add a test to ensure the new rendering component generates as expected in [padrino-gen/test/test\_project\_generator.rb](https://github.com/padrino/padrino-framework/blob/0.17.0/padrino-gen/test/test_project_generator.rb#L566-L570):


```ruby
# padrino-gen/test/test_project_generator.rb
it 'should properly generate for haml' do
  out, = capture_io { generate(:project, 'sample_project', "--root=#{@apptmp}", '--renderer=haml', '--script=none') }
  assert_match(/applying.*?haml.*?renderer/, out)
  assert_match_in_file(/gem 'haml'/, "#{@apptmp}/sample_project/Gemfile")
end
```


and finally let's update the README for `padrino-gen` to reflect the new component in [padrino-gen/README.rdoc](http://github.com/padrino/padrino-framework/blob/master/padrino-gen/README.rdoc):


```ruby
# padrino-gen/README.rdoc
renderer::   none  (default), slim, erb, liquid, haml
```


When adding a new rendering engine, you do not need to add admin templates for
it: generating Padrino Admin views in Haml or Slim is deprecated, and in
Padrino 1.0 admin templates will be ERB-only. Existing Haml and Slim admin
views keep working at runtime while their renderer gem stays in the Gemfile.


This completes the full integration of a rendering engine into Padrino. Once all of this has been finished in your github fork, send us a pull request and assuming you followed these instructions properly and the engine actually works when generated, we will include the component into the next Padrino version crediting you for the contribution!

