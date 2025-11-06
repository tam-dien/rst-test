.. file-id: 67925
.. generated: 2025-11-06T03:45:14.128916Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Curabitur sodales ligula in libero.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_79.png
    :align: center
    :width: 120px

    Demo figure.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 240px
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python

    print('hello')
.. figure:: /images/fig_79.png
    :align: right
    :width: 50%

    Demo figure.
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_20.png
    :align: left
    :width: 480px

    Demo figure.
.. figure:: /images/fig_45.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 480px

.. separator: 1

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. code-block:: json

    { "k": "v" }
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python

    print('hello')
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_92.png
    :align: left
    :width: 120px

    Sample caption.

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 50%
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 480px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops
