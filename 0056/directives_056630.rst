.. file-id: 56630
.. generated: 2025-11-06T03:45:11.327284Z

Directive Stress Suite
======================

.. code-block:: bash

    echo hello
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_8.png
    :alt: icon
    :align: center
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_63.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 480px
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_66.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 240px

.. separator: 8

.. code-block:: json

    { "k": "v" }
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_3.png
    :alt: icon
    :align: center
    :width: 120px
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 120px

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_57.png
    :align: right
    :width: 120px

    Demo figure.
.. figure:: /images/fig_23.png
    :align: right
    :width: 240px

    Performance case.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Important

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_3.png
    :alt: figure
