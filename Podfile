platform :ios, '17.0'

target 'PopcornSwirl' do
  use_frameworks!

  pod 'FirebaseAuth', '~> 12.0'
  pod 'FirebaseFirestore', '~> 12.0'
  pod 'Google-Mobile-Ads-SDK'
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      current_version = config.build_settings['IPHONEOS_DEPLOYMENT_TARGET']

      if current_version.nil? ||
         Gem::Version.new(current_version) < Gem::Version.new('17.0')
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '17.0'
      end
    end
  end
end
