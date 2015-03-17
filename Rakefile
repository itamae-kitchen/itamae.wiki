require 'itamae'
require 'erb'

desc "Generate pages"
task :generate do
  resource_template = File.read("resource.md.erb")

  resource_names = []
  Itamae::Resource.constants.map do |c|
    Itamae::Resource.const_get(c)
  end.select do |c|
    anc = c.ancestors
    anc.shift # == c
    anc.include?(Itamae::Resource::Base)
  end.each do |c|
    name = c.name.split('::').last.scan(/[A-Z][^A-Z]*/).map(&:downcase).join('_')
    attributes = c.defined_attributes
    actions = c.instance_methods.map(&:to_s).map {|m| if m =~ /\Aaction_(.+)\z/; $1; end }.compact

    open("#{name} resource.md", 'w') do |f|
      f.write ERB.new(resource_template, nil, '-').result(binding)
    end

    resource_names << name
  end

  open("Resources.md", 'w') do |f|
    f.write ERB.new(File.read("resources.md.erb"), nil, '-').result(binding)
  end
end
