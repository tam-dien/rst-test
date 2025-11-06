.. file-id: 53560
.. generated: 2025-11-06T03:45:10.720358Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_81.png
    :align: right
    :width: 480px

    Sample caption.
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 120px
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_36.png
    :align: right
    :width: 480px

    Sample caption.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 10

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_96.png
    :align: left
    :width: 50%

    Sample caption.
.. figure:: /images/fig_17.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_14.png
    :align: left
    :width: 50%

    Test only.
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_22.png
    :align: center
    :width: 120px

    Test only.
.. figure:: /images/fig_56.png
    :align: center
    :width: 120px

    Caption with *emphasis*.

.. separator: 10

.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_4.png
    :alt: icon
    :align: center
    :width: 240px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 8

.. code-block:: toml

    a = 1
b = 2
.. code-block:: bash

    echo hello
.. figure:: /images/fig_34.png
    :align: center
    :width: 120px

    Sample caption.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_72.png
    :align: right
    :width: 75%

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: text

    console.log("hello")

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 480px
.. code-block:: bash

