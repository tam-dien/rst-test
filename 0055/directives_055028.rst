.. file-id: 55028
.. generated: 2025-11-06T03:45:11.003301Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 240px
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 480px
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 50%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. admonition:: FYI

    Curabitur sodales ligula in libero.

.. separator: 8

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_32.png
    :align: left
    :width: 480px

    Demo figure.

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_25.png
    :align: left
    :width: 75%

    Sample caption.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. code-block:: python

    print('hello')

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_1.png
    :alt: icon
    :align: right
    :width: 240px
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_56.png
    :align: right
    :width: 75%

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python

    print('hello')

.. separator: 1

.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }

.. separator: 2

.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 1

.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
