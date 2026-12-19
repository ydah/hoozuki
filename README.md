<h1 align="center">
  <a href="https://ydah.github.io/hoozuki/"><img src="docs/gem.svg" width="80" alt=""></a><br>
  hoozuki (鬼灯)
</h1>

<p align="center">
  <a href="https://rubygems.org/gems/hoozuki"><img src="https://img.shields.io/gem/v/hoozuki?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="hoozuki.gemspec"><img src="https://img.shields.io/badge/Ruby-3.2%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.2"></a>
  <a href="https://github.com/ydah/hoozuki/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/hoozuki/ci.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
</p>

<p align="center">
  <a href="https://ydah.github.io/hoozuki/">Website</a> · <a href="#installation">Installation</a> · <a href="#usage">Usage</a>
</p>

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
