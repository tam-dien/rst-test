.. file-id: 23699
.. generated: 2025-11-06T03:45:05.245675Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")

.. separator: 10

.. figure:: /images/fig_59.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_90.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 5

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_29.png
    :align: right
    :width: 240px

    Demo figure.
.. code-block:: toml

    a = 1
b = 2

.. separator: 6

.. figure:: /images/fig_61.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 1

.. admonition:: Note

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.

.. separator: 5

.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_82.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.
.. figure:: /images/fig_21.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_40.png
    :align: left
    :width: 240px

    Test only.
.. code-block:: bash

    echo hello
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_95.png
    :align: right
    :width: 50%

    Sample caption.
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 75%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_87.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
