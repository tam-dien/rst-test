.. file-id: 67101
.. generated: 2025-11-06T03:45:13.957201Z

Directive Stress Suite
======================

.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 2

.. figure:: /images/fig_56.png
    :align: left
    :width: 120px

    Test only.
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 50%
.. note::

    Curabitur sodales ligula in libero.
.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 240px

.. separator: 5

.. figure:: /images/fig_28.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. code-block:: python

    print('hello')
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_67.png
    :align: right
    :width: 480px

    Demo figure.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_8.png
    :alt: icon
    :align: left
    :width: 480px
.. figure:: /images/fig_52.png
    :align: right
    :width: 480px

    Sample caption.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. figure:: /images/fig_87.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. code-block:: toml

    a = 1
b = 2

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_84.png
    :align: left
    :width: 120px

    Performance case.
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 75%
.. code-block:: text

    console.log("hello")
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 50%

.. separator: 5

.. figure:: /images/fig_38.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
