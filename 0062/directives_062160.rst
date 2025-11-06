.. file-id: 62160
.. generated: 2025-11-06T03:45:12.789951Z

Directive Stress Suite
======================

.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 120px
.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 75%
.. code-block:: bash

    echo hello
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_30.png
    :align: center
    :width: 75%

    Caption with *emphasis*.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 50%
.. figure:: /images/fig_10.png
    :align: right
    :width: 120px

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_39.png
    :align: right
    :width: 50%

    Sample caption.

.. separator: 1

.. figure:: /images/fig_97.png
    :align: right
    :width: 480px

    Demo figure.

.. separator: 7

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_66.png
    :align: right
    :width: 240px

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 50%

.. separator: 7

.. code-block:: bash

    echo hello

.. separator: 4

.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 240px

.. separator: 9

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
.. code-block:: bash

    echo hello
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 6

.. XXX::
