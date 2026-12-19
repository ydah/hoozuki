<div align="center">

# Hoozuki (鬼灯)

<p align="center">
  <a href="https://rubygems.org/gems/hoozuki"><img src="https://img.shields.io/gem/v/hoozuki?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/hoozuki"><img src="https://img.shields.io/gem/dt/hoozuki?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="hoozuki.gemspec"><img src="https://img.shields.io/badge/Ruby-3.2%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.2"></a>
  <a href="https://github.com/ydah/hoozuki/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/hoozuki/ci.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/hoozuki/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/hoozuki/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://github.com/ydah/hoozuki/actions/workflows/zizmor.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/hoozuki/zizmor.yml?style=flat-square&amp;branch=main&amp;label=zizmor" alt="zizmor status"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/hoozuki/issues"><img src="https://img.shields.io/github/issues/ydah/hoozuki?style=flat-square&amp;label=issues" alt="Open issues"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> · <a href="#usage">Usage</a> · <a href="#license">License</a>
</p>

</div>

A hobby regex engine written in Ruby. Designed to be simple and efficient for educational purposes.
Currently supports 2 engines:
- DFA Based Engine
- VM Based Engine

## Installation

```bash
gem install hoozuki
```

## Usage

```ruby
require 'hoozuki'
regex = Hoozuki.new('a(bc|de)*f') # Or Hoozuki.new('a(bc|de)*f', engine: :dfa) for DFA based engine
regex.match?('abcdef') # => true
regex.match?('adef')   # => true
regex.match?('xyz')    # => false
```

If you want to use the VM based engine:

```ruby
require 'hoozuki'
regex = Hoozuki.new('a(bc|de)*f', engine: :vm)
regex.match?('abcdef') # => true
regex.match?('adef')   # => true
regex.match?('xyz')    # => false
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
