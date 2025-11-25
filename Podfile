# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'
platform :ios, '15.0'
use_frameworks! :linkage => :static   # ← static linkage
inhibit_all_warnings!

target 'Bubbl App' do
  # Comment the next line if you don't want to use dynamic frameworks
  # use_frameworks!
  pod 'Bubbl-Sdk', '2.0.7'

  #Firebase dependencies
  pod 'FirebaseCore', :modular_headers => true
  pod 'Firebase/Messaging', :modular_headers => true

  # Pods for Bubbl Internal

end

post_install do |installer|
  # 1️⃣ Disable the macOS 14+ script sandbox
  require 'find'
  Find.find('Pods/Target Support Files') do |path|
    next unless path.end_with?('.sh')
    system('xattr', '-d', 'com.apple.quarantine', path) rescue nil
    system('xattr', '-d', 'com.apple.provenance', path) rescue nil
    system('chmod', '+x', path)
  end

  # 2️⃣ Delete unnecessary "[CP] ..." shell-script phases
  installer.pods_project.targets.each do |t|
    t.shell_script_build_phases
     .select { |p| p.name&.start_with?('[CP]') }
     .each { |p| t.build_phases.delete(p) }
  end
end