# Uncomment the next line to define a global platform for your project
platform :ios, '17.0'

target 'PopcornSwirl' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!

  # Pods for PopcornSwirl

pod 'Firebase/Auth'
pod 'Firebase/Firestore'
pod 'Google-Mobile-Ads-SDK'

end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      minimum_version = Gem::Version.new('17.0')
      current_version = config.build_settings['IPHONEOS_DEPLOYMENT_TARGET']

      if current_version.nil? ||
         Gem::Version.new(current_version) < minimum_version
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '17.0'
      end
    end
    
    # Compatibility workaround for legacy dependency headers.
    if ['GoogleUtilities', 'nanopb', 'GoogleDataTransport', 'leveldb-library'].include?(target.name)
      target.build_configurations.each do |config|
        config.build_settings['ENABLE_MODULE_VERIFIER'] = 'NO'
        config.build_settings['CLANG_WARN_QUOTED_INCLUDE_IN_FRAMEWORK_HEADER'] = 'NO'
      end
    end
    
    if ['GoogleDataTransport', 'GoogleDataTransportCCTSupport'].include?(target.name)
      target.build_configurations.each do |config|
        config.build_settings['GCC_TREAT_WARNINGS_AS_ERRORS'] = 'NO'
      end
    end

    # Remove the unsupported compiler flag from BoringSSL-GRPC.
    if target.name == 'BoringSSL-GRPC'
      target.source_build_phase.files.each do |file|
        next unless file.settings && file.settings['COMPILER_FLAGS']

        flags = file.settings['COMPILER_FLAGS'].split
        flags.reject! { |flag| flag == '-GCC_WARN_INHIBIT_ALL_WARNINGS' }

        file.settings['COMPILER_FLAGS'] = flags.join(' ')
      end
    end
  end
end
